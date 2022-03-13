Interfaces
* /etc/network/interfaces
`auto eth0`
`iface eth0 inet static `
  `address 192.168.0.10`
  `netmask 255.255.255.0`
  `gateway 192.168.0.1`
  `dns-nameservers 4.4.4.4`
  `dns-nameservers 8.8.8.8`

DNS Resolv
* /etc/resolv.conf
nameserver 8.8.8.8 # Replace with your nameserver ip
nameserver 4.4.4.4 # Replace with your nameserver ip

Name service switch
* /etc/nsswitch.conf
`Kollar först i files (/etc/hosts) därefter skickas frågan vidare till DNS resolvers specifierade i (/etc/resolv.conf)`