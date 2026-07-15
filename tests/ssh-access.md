\# Restricted SSH Access Test



\## Objective



Verify that the firewall allows SSH connections only from the authorized client.



\## Configuration



\- Authorized client: `172.20.0.20`

\- SSH server: `172.21.0.30`

\- Port: `22/TCP`



\## Applied Rule



```nft

ct state new ip saddr 172.20.0.20 ip daddr 172.21.0.30 tcp dport 22 counter accept



\## Test



```powershell

docker compose exec client nc -zv -w 5 172.21.0.30 22

```

