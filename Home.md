Welcome to the Linux-network wiki!
Linux数据包接收流程：
non-NAPI:
1.数据包到达网卡
2.网卡触发中断
3.根据中断号调用handler
4.handler会从网卡中拷贝出数据包到sk_buff中，并初始化一些属性
5.handler调用netif_rx，后者会将这个设备对应的backuplog_dev(也是一个net_device结构体)附加到poll_list中，同时将数据包放到softnet_data的input_pkt_queue尾部
6.触发软中断
7.软中断处理函数发现poll_list非空，于是遍历poll_list，对每个设备调用poll方法。在non-NAPI中，poll是内核提供的默认方法，处理逻辑就是从softnet_data的input_pkt_queue取出数据包然后进行处理

NAPI:
1.数据包到达网卡
2.网卡触发中断
3.根据中断号调用handler
4.handler将这个设备放到poll_list中
5.触发软中断
6.软中断处理函数发现poll_list非空，于是遍历poll_list，对每个设备调用poll方法。对于NAPI其poll方法就是驱动自己实现的了

poll的处理入口函数 
	|--netif_receive_skb //net/core/dev.c
		|--netif_receive_skb_internal
			|--__netif_receive_skb//
				|--__netif_receive_skb_core//
		

数据包接收过程：
	当一个数据包到来时，NIC会产生一个中断，这时，它会执行中断处理全程。
	(1), NON-NAPI方式：
		如3c59x中的vortex_interrupt(),它会判断寄存器的值作出相应的动作：
			if (status & RxComplete) 
				vortex_rx(dev); 
		如上，当中断指示有数据包在等待接收，这时，中断例程会调用接收函数vortex_rx(dev)
		
	vortex_interrupt// -->drivers/net/ethernet/3com/3c59x.c
		if (status & RxComplete)
            vortex_rx(dev);//接收处理函数
			
	
	vortex_rx//
		netdev_alloc_skb//分配空间
		skb_reserve(skb, 2)//
		eth_type_trans(skb, dev)//获取协议类型
		netif_rx(skb)//netif的接收处理函数
		
	eth_type_trans//协议处理函数(获取当前传入的sk_buff数据包的协议类型)
	
	__be16 eth_type_trans(struct sk_buff *skb, struct net_device *dev)
	{
		unsigned short _service_access_point;
		const unsigned short *sap;
		const struct ethhdr *eth;

		//将接收到的net_device赋值给skb
		skb->dev = dev;
		//将skb的mac头指针赋值
		skb_reset_mac_header(skb);
		//将skb->data下移，跳过以太头
		skb_pull_inline(skb, ETH_HLEN);
		eth = eth_hdr(skb);

		if (unlikely(is_multicast_ether_addr(eth->h_dest))) {
			//判断是否为广播和组播报文，如果是则给skb->pkt_type进行赋值
			if (ether_addr_equal_64bits(eth->h_dest, dev->broadcast))
				skb->pkt_type = PACKET_BROADCAST;
			else
				skb->pkt_type = PACKET_MULTICAST;
		}
		else if (unlikely(!ether_addr_equal_64bits(eth->h_dest,
							   dev->dev_addr)))
			//如果报文的目的mac不是接收设备的mac，设置skb->pkt_type
			skb->pkt_type = PACKET_OTHERHOST;
			
		/*
		 * Some variants of DSA tagging don't have an ethertype field
		 * at all, so we check here whether one of those tagging
		 * variants has been configured on the receiving interface,
		 * and if so, set skb->protocol without looking at the packet.
		 */
		if (unlikely(netdev_uses_dsa(dev)))
			return htons(ETH_P_XDSA);

		if (likely(ntohs(eth->h_proto) >= ETH_P_802_3_MIN))
			return eth->h_proto;

		/*
		 *      This is a magic hack to spot IPX packets. Older Novell breaks
		 *      the protocol design and runs IPX over 802.3 without an 802.2 LLC
		 *      layer. We look for FFFF which isn't a used 802.2 SSAP/DSAP. This
		 *      won't work for fault tolerant netware but does for the rest.
		 */
		sap = skb_header_pointer(skb, 0, sizeof(*sap), &_service_access_point);
		if (sap && *sap == 0xFFFF)
			return htons(ETH_P_802_3);

		/*
		 *      Real 802.2 LLC
		 */
		 
		return htons(ETH_P_802_2);
	}
	
	struct packet_type// -->include/linux/netdevice.h
	
	|-->netif_rx//处理接收数据的核心函数 net/core/dev.c
		|-->netif_rx_internal// 内核接口net/core/dev.c
			|-->enqueue_to_backlog// 内核接口net/core/dev.c
			
			
	drivers/net/ethernet/realtek/8139cp.c
	8139cp芯片的数据流程分析：
	|-->cp_driver//驱动入口
		|-->cp_init_one//探针
			|-->cp_rx_poll//poll调用方法
				|-->cp_rx_skb//
					|-->napi_gro_receive //net/core/dev.c
						|-->napi_skb_finish
							|-->netif_receive_skb_internal
								|-->__netif_receive_skb
									|-->
		
		|-->cp_remove_one//卸载
		
	|-->net_dev_init//dev初始化，新建一个dev时会调用此函数
		|-->net_tx_action(NET_TX_SOFTIRQ)//注册发送信号函数
		|-->net_rx_action(NET_RX_SOFTIRQ)//注册接收信号函数

|-->net_dev_init//net/core/dev.c
        |-->sd->backlog.poll = process_backlog//在后续的net_rx_action中会用到该回调函数
        |-->net_tx_action(NET_TX_SOFTIRQ)//绑定发送函数,当数据需要发送事触发该信号
        |-->net_rx_action(NET_RX_SOFTIRQ)//绑定接收函数,当有数据接收时会发送该中断信号
            |-->napi_poll//获取一个节点，进行数据处理
                |-->n->poll(process_backlog)//n是结构体napi_struct，调用poll方法，该方法实际调用的是process_backlog
                    |-->__netif_receive_skb//数据接收
                        |-->__netif_receive_skb_core//
                            |-->pt_prev->func(ip_rcv)//回调函数, 实际调用的是ip_rcv//net/ipv4/af_inet.c
                                |-->NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING, net, NULL, skb, dev, NULL, ip_rcv_finish)//开始和netfilter关联起来，如果NF_INET_PRE_ROUTING无hook,则最终将调用ip_rcv_finish函数//net/ipv4/ip_input.c