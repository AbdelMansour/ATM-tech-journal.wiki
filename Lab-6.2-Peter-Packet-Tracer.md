### IP Table
One of my main struggles was figuring out how to increment value for each group of ips. As well as figuring out the start and end hosts for each group, but eventually figured it out. 

Sales: **1200 hosts** needed, with the network starting at **172.16.0.0** and ending with **172.16.7.255** with a cidr of **/21** and is incremented by **8 (third)**

Manufacturing: **612 hosts** needed, with the network starting at **172.16.8.0** and ending with **172.16.11.255** with a cidr of **/22** and is incremented by **4 (third)**

Engineering: **31 hosts** needed, with the network starting at **172.16.12.0** and ending with **172.16.12.63** with a cidr of **/26** and is incremented by **64**

Accounting: **24 hosts** needed, with the network starting at **172.16.12.64** and ending with **172.16.12.95** with a cidr of **/27** and is incremented by **32**

HR: **10 hosts** needed, with the network starting at **172.16.12.96** and ending with **172.16.12.111** with a cidr of **/28** and is incremented by **16**

Mumbai<->North America: **2 hosts** needed, with the network starting at **172.16.12.112** and ending with **172.16.12.115** with a cidr of **/30** and is incremented by **4**
***

