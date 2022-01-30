A little word about the format allowed for IPs/CIDR.

- You can add multiples ip by separation them by comma `,`, or semi colon `;` .
- You can also use CIDR notation

Example of valids entries : 
 * `127.0.0.1` => IPv4 alone
 * `::1` => IPv6 alone
 * `192.168.0.0/16` => IPv4 CIDR
 * `127.0.0.1;192.168.0.0/16` => multiple IP separated by semi colon
 * `127.0.0.1,192.168.0.0/16` => multiple IP separated by coma
 * `127.0.0.1 ;192.168.0.0/16 ,10.0.0.0/8` => mix, IP / CIDR, semi colon / coma, spaces 
 * `::1 ; 127.0.0.1 ; 192.168.0.0/16 ; 10.0.0.0/8 ; 172.16.0.0/12` => mix IPv6 / IPv4 / IPs and CIDR