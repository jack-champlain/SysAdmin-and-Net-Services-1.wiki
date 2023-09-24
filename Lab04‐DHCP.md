using pUTTY ssh into your dhcp01 using the name from wks01
installed dhcp using an elevated user and the yum install command
we then opened dhcp's config file using a text editor, /etc/dhcp/dhcpd.conf
added our subnet and netmask, and well as the routers, domains and the range
we then had to configure our firewall to allow dhcp requests
firewall--cmd --add-service=dhcp --permanent
after this we changed the ip on our wks01 to dynamic routing
to change default lease time edit dhcpd.conf file and add max and default lease time in conf file


domain server




