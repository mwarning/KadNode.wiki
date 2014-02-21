Welcome to the KadNode wiki!

Here is a random collections of stuff about KadNode that will have to be split into different pages at some time.

##FAQ
* **What is KadNode?**  
    KadNode is a tool for DynDNS using a P2P swarm. KadNode runs in the background and intercepts and
    answers domains request for the .p2p domain. It offers a command line interface and configuration
    file to manage it's behavior. It works on *nix Systems (Debian etc.) and has a very low resource
    consumption.
* **How to start?**  
    See the [Howto Start](https://github.com/mwarning/KadNode/wiki/Start).
* **How does KadNode intercept DNS reqests?**  
    Name Service Switch (NSS) support (see /etc/nsswitch.conf). KadNode also includes a basic DNS server that listens on local requests but you need to be configure your computer.
* **So, it's all about DNS?**  
    No, KadNode is not traditional DNS. It just maps and 20 byte identifiers (or sha1(some-string)) to IP addresses. Everybody can announce identifiers. Use verification like HTTPS or other cryptography mechanisms.
* **Does KadNode offer authentication/verification?**  
    Yes, KadNode has an extension (called 'auth') to create a public/secret key pair and to lookup nodes using the public key as you would use a domain name. The resolved IP addresses are those of nodes that have the corresponding secret key. Keep in mind that this approach is vulnerable to a man-in-the-middle attack.
* **How to compile KadNode without UPNP, NAT-PMP or authentication (libsodium) support?**  
    Edit the FEATURES variable in Makefile and remove 'upnp', 'natpmp' or 'auth'.
* **How does the authentication work?**  
    See the page for [Authentication Details](https://github.com/mwarning/KadNode/wiki/Cryptography-Details).
* **What is "fatal error: sodium.h: No such file or directory"?**  
    When you try to compile KadNode, then you need to have [libsodium](https://github.com/jedisct1/libsodium) installed. There is a Debian package for libsodium on the [release page](https://github.com/mwarning/KadNode/releases). Otherwise, see Build&Installation below.

###Features
* IPv4/IPv6 support
* Optional Local Interfaces:
  * Command Line
  * NSS (Name Service Switch)
  * DNS server
  * web interface
* LAN Peer discovery (enabled when no nodes are known)
  * LAN Multicast discovery every 5 minutes
  * Ping of all nodes in a given peer file every 5 minutes
* Import peer file on startup (also when all nodes has been disconnecting)
* Export peer file on shutdown / load peers from file on start
* Optional public/secret key authentication support
* UPnP/NAT-PMP support. When announcing an indentifier along with a port (>1),
  UPnP/NAT-PMP will be used to tell the router to forward those external port to
  the local machines port.

### Build&Installation
To build KadNode with all features, you first need to build and install libsodium (if the auth feature will be enabled):

    wget https://github.com/jedisct1/libsodium/releases/download/0.4.5/libsodium-0.4.5.tar.gz
    tar -xvzf libsodium-0.4.5.tar.gz
    cd libsodium-0.4.5
    ./configure && make %% sudo make install

Now build and install KadNode:

    git clone git@github.com:mwarning/KadNode.git
    cd KadNode
    make && sudo make install

Before doing make, you can set the features variable to included the features you like to use.

### Authentication
KadNode can authenticate nodes based on public/secret keys.
The authentication code is based on libsodium.

Let's image two computers A (10.0.0.1) and B (10.0.0.2).
First, generate a public/secret key pair:

    kadnode --auth-gen-keys
    public key: 70feb02409ab6d21a1888f81ff12d9aa4520768ecea8bac00a9574247dd0b065
    secret key: d5bcf6f4f64c8d1d51aa953f5365a47b4378bdc386d540cda05574f8d1f0530670feb02409ab6d21a1888f81ff12d9aa4520768ecea8bac00a9574247dd0b065

Start KadNode on computer A and use the secret key as value to be announced:

    kadnode --value-id d5bcf6f4f64c8d1d51aa953f5365a47b4378bdc386d540cda05574f8d1f0530670feb02409ab6d21a1888f81ff12d9aa4520768ecea8bac00a9574247dd0b065

Now bootstrap KadNode into a network. For the very first start you need to add a bootstrap node.
Either use kadnode-ctl or the console that KadNode offers when started in foreground.

    kadnode-ctl import bttracker.debian.org

On computer B the command are similar. Start KadNode and bootstrap it into the same network:

    kadnode
    kadnode-ctl import bttracker.debian.org

After a few seconds you should be able to resolve the public key:

    kadnode lookup 70feb02409ab6d21a1888f81ff12d9aa4520768ecea8bac00a9574247dd0b065
    10.0.0.1:6881

The lookup can also be done in the browser for `70feb02409ab6d21a1888f81ff12d9aa4520768ecea8bac00a9574247dd0b065.p2p` or in any place that accepts a domain name.
You may need to resolve multiple times and it may take up to 10 seconds before a resolve succeeds the first time.

#### Details
Kadnode recognizes a public and secret key by its length and being a hexadecimal string.
When providing a private key as value id, a KadNode peer will extract the public key
from the secret key and announce the sha1 hash of the hexadecimal public key string.
Other peers that try to resolve a public key (the sha1 hash of the public key), will send a random
16 byte value (called a challenge) to the announcing peer. The challenge will be signed
using the secret key and send back. If the signed challenges matches the send out challenge and
public key, then the peer is verified.

A challenge will be computed once for every peer and send up to 10 times (one every second).
After a challenge has been verified, the challenge will be discarded in order to indicate
that the peer has been authenticated.

### Multicast Peer Discovery
A KadNode instance that knows no other peer sends a multicast message every 5 minutes
to discovery new nodes. The message format is based on, but not compatible with, BitTorrents
Local Peer Discovery or a HTTP request. A message send by KadNode to a multicast address looks like this:

    DHT-SEARCH * HTTP/1.0\r\n
    Port: %u\r\n
    Server: KadNode\r\n
    Version: 0.4\r\n
    \r\n
    \r\n
(\r\n is the common a carriage return/newline line end used in HTTP headers)

### Traffic measurement:
Some information about the traffic generated by a KadNode running instance.
A KadNode instance was boostrapped using "kadnode-ctl import bttracker.debian.org".
After around 30 minutes the number of nodes has settled to 152 known nodes.
Then the input/output packets and bytes were counted:

Over 10 minutes:
* Input: 65 packets consisting of 8989 bytes
* Output: 81 packets consisting of 8415 bytes
* All: 146 packets (~17KB data)

Over 30 minutes:
* Input: 194 packets consisting of 27247 bytes
* Output: 250 packets consisting of 26090 bytes
* All: 444 packets (~52KB data)


The number of known nodes was constant over those times.

#### Measurement method:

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

### Forwarding DNS queries to KadNode on OpenWrt
The DNS forwarder on OpenWrt is dnsmasq.
To instruct dnsmasq to use KadNode to resolve all DNS request for the .p2p domain using KadNode,
you need to add just one line in /etc/config/dhcp. It is easier to do it on the command line:

    uci add_list dhcp.@dnsmasq[0].server='/p2p/::1#5353'
    uci commit

KadNode will act as an upstream DNS-Server for the .p2p top level domain.
###Logging
When KadNode is started as daemon (in background), the logging output is written to /var/log/syslog.