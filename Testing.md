# Network
## Network restriction
To set network restriction: https://github.com/magnific0/wondershaper  
sudo ./wondershaper -a enp42s0 -d(download) 2000 (in kb)  
sudo ./wondershaper -a enp42s0 -u(upload) -c (clear)

## Drop udp
sudo iptables -A INPUT -i enp42s0 -p udp --dport 1025:65535 -j DROP  <-- add  
sudo iptables -A OUTPUT -o enp42s0 -p udp --dport 1025:65535 -j DROP  
sudo iptables -D INPUT -i enp42s0 -p udp --dport 1025:65535 -j DROP  <-- remove  
sudo iptables -D OUTPUT -o enp42s0 -p udp --dport 1025:65535 -j DROP  

For name enp42s0 -> run ifconfig

To ensure rules added or removed sudo iptables -L

