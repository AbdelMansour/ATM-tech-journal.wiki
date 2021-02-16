## How to do dump ARP cache in xbuntu 

* Clear ARP cache and validate:

Run command: ip -s -s neigh flush all
Run command: arp -n

* Clear the DNS cache:

Run command: service nscd restart

***