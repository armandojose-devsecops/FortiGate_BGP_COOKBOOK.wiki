### Welcome to the Fortigate BGP cookbook of example configuration and debug commands wiki!






**BGP with two ISPs for multi-homing, each advertising a default gateway and a full routing table. Uses route-map, prefix list, weight**

> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee1



**Prevent our Fortigate from becoming a transit AS, do not advertise learned via eBGP routes. Uses route-map, aspath-list**


> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee2


**Force FG1 to advertise default route without having one in RIB and without using blackhole routing. Uses default-originate**

> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee3


**Limit announced connected routes to 3.3.3.3 only. Uses route-map with redistribution**

> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee4


**Secure BGP session between ISP1 and FG3 with one way hash. Uses MD5 authentication**


> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee5


**Make sure we can see received routing advertisements before and after any filtering is applied. Uses soft reconfiguration**


> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee6


**Set up BGP peering between FG3 and FG1 using loopback in FG3**


> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee7


**Remotely Triggered Black Hole Routing configuration**

> > https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/#ee8


****The BGP configuration flow in general is:****



<img width="479" height="307" alt="image" src="https://github.com/user-attachments/assets/4ecb7529-a465-4a23-b542-954e29175d4b" />






List of all useful BGP debug and verification commands:


**show router bgp**

**get router info bgp summary**

**get router info bgp network**

**get router info routing-table bgp**

**get router info bgp neighbors**

**get router info bgp neighbors advertised-routes**

**get router info bgp neighbors routes**

**get router info bgp neighbors received-routes**

**diagnose sys tcpsock | grep 179**

**diagnose ip router bgp level info**

**diagnose ip router bgp all enable**

**exec router clear bgp all**





**BGP with two ISPs for multi-homing, each advertising default gateway and full routing table**



Task: Configure 2 BGP peerings with different providers, each ISP advertising to us (FG3, AS 1680) both, default and Internet routes. Limit the learned routes from each ISP to default route only. Advertise to both ISPs our internal network of 10.10.10.1, making sure clients on the Internet prefer ISP1 (AS 111) to reach this network. Also we want to use ISP1 to reach the Internet, and only if it fails to use ISP2.

Solution:

The topology of this case:

Fortigate BGP case 1 network topology diagram



<img width="437" height="260" alt="image" src="https://github.com/user-attachments/assets/561466e8-27da-455c-aba3-2294dcff255c" />



FG3, AS1680:

   *  Create prefix list to allow ONLY default route (0.0.0.0/0) and deny everything else.



config router prefix-list
    edit "accept-dflt-only"
        config rule
            edit 1
                set prefix 0.0.0.0 0.0.0.0
                unset ge
                unset le
            next
        end
    next
end






    * Prefer ISP1 to reach the Internet, having ISP2 as backup in case of failure. The easiest way to do so is via weight setting, which can be used inside config neighbor to set the weight for ALL routes learned from this neighbor. Or it can be used by first config route prefix-list to match specific route(s), then setting the weight for these specific matched routes inside config router route-map, which in turn will be applied to the neighbor. The other way would be to increase Local Preference of the routes learned from ISP1, but this would require to configure route-map, an additional extra step.
    Here we are not trying to prefer specific routes via ISP1 but all routes learned from it, so I will set weight on the neighbor.

    * The next step is to make sure my advertised route 10.10.10.1 is reachable via both ISPs, but is preferred by Internet clients via ISP1. Usually you do it by prepending your own AS number to the advertised route(s). I create route-map to do so:










Based on this reference page:

https://yurisk.info/2020/05/20/fortigate-bgp-cookbook-of-example-configuration-and-debug/



