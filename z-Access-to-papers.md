Most papers can be accessed through a `*.edu` domain. So if you have access to your university's ssh server, you can create a SOCKS proxy tunnel to that server and set your browser to access the internet through it ([how to](https://www.digitalocean.com/community/tutorials/how-to-route-web-traffic-securely-without-a-vpn-using-a-socks-tunnel)):

`ssh -D 12345 -C YOUR_USERNAME@SSH_SERVER_NAME.edu`