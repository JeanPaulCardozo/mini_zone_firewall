\# Blocked Port Logging Test



\## Objective



Verify that the firewall logs blocked TCP connection attempts.



\## Configuration



\- Client: `172.20.0.20`

\- Web server: `172.21.0.20`

\- Blocked port: `81/TCP`

\- NFLOG group: `1`

\- Log file: `/var/log/ulog/firewall.log`



\## Applied Rule



```nft

ip saddr 172.20.0.20 ip daddr 172.21.0.20 tcp dport 81 log prefix "MZFW DROP port-81 " group 1 counter drop







```test



docker compose exec client nc -zv -w 5 172.21.0.20 81



```



```Log verification
docker compose exec firewall cat /var/log/ulog/firewall.log

```



