Welcome to the KadNode wiki!

Traffic measurement:
Node with 152 known nodes over 10 minutes: 146 packets (~17KB data)  
The number of known nodes was constant over that time.

    port=6881
    
    iptables -N TRAFFIC_ACCT_IN
    iptables -N TRAFFIC_ACCT_OUT
    
    iptables -I INPUT -p udp --dport $port -j TRAFFIC_ACCT_IN
    iptables -I OUTPUT -p udp --sport $port -j TRAFFIC_ACCT_OUT
    
    iptables -A TRAFFIC_ACCT_IN -p udp
    iptables -A TRAFFIC_ACCT_OUT -p udp

Clear counters:

    iptables -Z TRAFFIC_ACCT_IN
    iptables -Z TRAFFIC_ACCT_OUT

View counters:

    iptables -L TRAFFIC_ACCT_IN -n -v -x
    iptables -L TRAFFIC_ACCT_OUT -n -v -x
