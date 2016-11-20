* call stack
    #0  tcp_v4_conn_request (sk=0x61daa700, skb=0x61cae780) at /home/solofox/kernel/mainline/linux/net/ipv4/tcp_ipv4.c:1466
    #1  0x00000000601b5af1 in tcp_rcv_state_process (sk=sk@entry=0x61daa700, skb=skb@entry=0x61cae780, th=0x61dc61e2, 
        len=<optimized out>) at /home/solofox/kernel/mainline/linux/net/ipv4/tcp_input.c:5621
    #2  0x00000000601bbf59 in tcp_v4_do_rcv (sk=sk@entry=0x61daa700, skb=skb@entry=0x61cae780)
        at /home/solofox/kernel/mainline/linux/net/ipv4/tcp_ipv4.c:1851
    #3  0x00000000601be43a in tcp_v4_rcv (skb=0x61cae780) at /home/solofox/kernel/mainline/linux/net/ipv4/tcp_ipv4.c:2037
    #4  0x00000000601a1426 in ip_local_deliver_finish (skb=0x61cae780)
        at /home/solofox/kernel/mainline/linux/net/ipv4/ip_input.c:218
    #5  ip_local_deliver (skb=0x61cae780) at /home/solofox/kernel/mainline/linux/net/ipv4/ip_input.c:258
    #6  0x00000000601a1906 in dst_input (skb=0x61cae780) at /home/solofox/kernel/mainline/linux/include/net/dst.h:454
    #7  ip_rcv_finish (skb=0x61cae780) at /home/solofox/kernel/mainline/linux/net/ipv4/ip_input.c:368
    #8  ip_rcv (skb=<optimized out>, dev=<optimized out>, pt=<optimized out>, orig_dev=<optimized out>)
        at /home/solofox/kernel/mainline/linux/net/ipv4/ip_input.c:446
    #9  0x00000000601854d4 in __netif_receive_skb_core (skb=0x61cae780, pfmemalloc=pfmemalloc@entry=false)
        at /home/solofox/kernel/mainline/linux/net/core/dev.c:3538
    #10 0x0000000060185758 in __netif_receive_skb (skb=<optimized out>) at /home/solofox/kernel/mainline/linux/net/core/dev.c:3575
    #11 0x00000000601857e5 in process_backlog (napi=0x602d51f0, quota=1) at /home/solofox/kernel/mainline/linux/net/core/dev.c:4029
    #12 0x0000000060185a61 in net_rx_action (h=<optimized out>) at /home/solofox/kernel/mainline/linux/net/core/dev.c:4190
    #13 0x000000006002f2a3 in __do_softirq () at /home/solofox/kernel/mainline/linux/kernel/softirq.c:253
    #14 0x000000006002f5b6 in invoke_softirq () at /home/solofox/kernel/mainline/linux/kernel/softirq.c:334
    #15 irq_exit () at /home/solofox/kernel/mainline/linux/kernel/softirq.c:367
    #16 0x0000000060012f37 in do_IRQ (irq=<optimized out>, regs=regs@entry=0x602afbc0)
        at /home/solofox/kernel/mainline/linux/arch/um/kernel/irq.c:295

* input arguments
** skb

