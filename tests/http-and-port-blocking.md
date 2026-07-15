\# HTTP Access and Blocked Port Test



\## Objective



Verify that the firewall allows authorized HTTP traffic and blocks unauthorized TCP traffic to port 81.



\## Configuration



\- Client: `172.20.0.20`

\- Web server: `172.21.0.20`

\- Allowed service: `80/TCP`

\- Explicitly blocked port: `81/TCP`



\## Applied Rules



```nft

ip saddr 172.20.0.20 ip daddr 172.21.0.20 tcp dport 80 accept



ip saddr 172.20.0.20 ip daddr 172.21.0.20 tcp dport 81 log prefix "MZFW DROP port-81 " group 1 counter drop

```



\## Allowed HTTP Test



```powershell

docker compose exec client wget -qO- http://172.21.0.20

```



\### Expected and Actual Result



The Nginx HTML page was returned successfully. This confirms that the firewall allows TCP traffic from the authorized client to the web server on port 80.



\## Blocked Port 81 Test



```powershell

docker compose exec client nc -zv -w 5 172.21.0.20 81

```



\### Expected and Actual Result



The connection timed out. The firewall counter increased and NFLOG recorded the blocked connection attempt.



\## Conclusion



The firewall correctly allows the required HTTP service while explicitly blocking and logging traffic to TCP port 81.

