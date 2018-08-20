Most papers can be accessed through a `*.wsu.edu` domain. So create a SOCKS proxy tunnel to WSU and set your browser to access the internet through it ([how to](https://www.digitalocean.com/community/tutorials/how-to-route-web-traffic-securely-without-a-vpn-using-a-socks-tunnel)):

`ssh -D 12345 -C YOUR_USERNAME@ssh1.eecs.wsu.edu`