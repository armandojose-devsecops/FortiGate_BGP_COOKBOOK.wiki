**### ## # Welcome to the Fortigate BGP cookbook of example configuration and debug commands wiki!**



[BGP with two ISPs for multi-homing, each advertising default gateway and full routing table. Uses route-map, prefix list, weight]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee1)

[Prevent our Fortigate from becoming a transit AS, do not advertise learned via eBGP routes. Uses route-map, aspath-list]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee2)

[Force FG1 to advertise default route without having one in RIB and without using blackhole routing. Uses default-originate]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee3)

[Limit announced connected routes to 3.3.3.3 only. Uses route-map with redistribution]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee4)

[Secure BGP session between ISP1 and FG3 with one way hash. Uses MD5 authentication]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee5)

[Make sure we can see received routing advertisements before and after any filtering is applied. Uses soft reconfiguration]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee6)

[Set up BGP peering between FG3 and FG1 using loopback in FG3]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee7)

[Remotely Triggered Black Hole Routing configuration]

(https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee8)


****The BGP configuration flow in general is:****

<img width="479" height="307" alt="image" src="https://github.com/user-attachments/assets/4ecb7529-a465-4a23-b542-954e29175d4b" />





Based on this reference page:

https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/



