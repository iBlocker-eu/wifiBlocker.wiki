User can block access from countries IP ranges (can select country or upload a text list):

![](https://www.2transfer.eu/github/pics/block_countries.JPG)

List of countries IDs available at [https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt](https://github.com/iBlocker-eu/iBlocker/blob/master/bulk-block-countries.txt)

An ipset list is created as below:
# ipset list

45.87.1X0.0/22

31.14.3Z.0/23

45.80.1A6.0/22

45.67.1B6.0/22

37.251.C92.0/21

45.80.D.0/22

and external access **from** those IP ranges would be blocked.
