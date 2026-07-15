# Mini Zone-Based Firewall

A Docker-based cybersecurity lab that implements a basic zone-based firewall with `nftables`.

## Overview

The lab contains three protected roles:

- A client that generates authorized test traffic.
- A firewall that routes and filters traffic between zones.
- Protected HTTP and SSH services.

No ports are published to the Windows host. All traffic tests run inside the Docker lab.

## Architecture

```mermaid
flowchart LR
    C["Client<br/>172.20.0.20"] --> F["Firewall<br/>172.20.0.10 / 172.21.0.10"]
    F --> W["Web Server<br/>172.21.0.20:80"]
    F --> S["SSH Server<br/>172.21.0.30:22"]
```

## Network Zones

| Zone | Subnet | Components |
|---|---|---|
| Client zone | `172.20.0.0/24` | Client and firewall client-side interface |
| Server zone | `172.21.0.0/24` | Firewall server-side interface, web server, and SSH server |

## Firewall Policy

The firewall uses a default deny policy:

```text
Allow only known and required traffic.
Drop all other forwarded traffic.
Log blocked connection attempts.
```

### Allowed Traffic

| Source | Destination | Protocol | Port | Purpose |
|---|---|---|---:|---|
| `172.20.0.20` | `172.21.0.20` | TCP | 80 | HTTP access to the web server |
| `172.20.0.20` | `172.21.0.30` | TCP | 22 | SSH access to the lab SSH server |
| Established connections | Related endpoint | TCP | Any | Return traffic for accepted connections |

### Blocked Traffic

| Source | Destination | Protocol | Port | Result |
|---|---|---|---:|---|
| `172.20.0.20` | `172.21.0.20` | TCP | 81 | Logged and dropped |
| Any unmatched forwarded traffic | Any | Any | Any | Logged and dropped |

## Logging

Blocked events are sent by `nftables` to NFLOG group `1`.

`ulogd` receives those events and writes them to:

```text
/var/log/ulog/firewall.log
```

## Requirements

- Docker Desktop
- Docker Compose

## Start the Lab

```powershell
docker compose up --build -d
docker compose ps
```

## Test HTTP Access

```powershell
docker compose exec client wget -qO- http://172.21.0.20
```

Expected result: the Nginx HTML page is returned.

## Test Blocked Port 81

```powershell
docker compose exec client nc -zv -w 5 172.21.0.20 81
```

Expected result: the connection times out.

## Test Restricted SSH Access

```powershell
docker compose exec client nc -zv -w 5 172.21.0.30 22
```

Expected result: the TCP connection succeeds because the request originates from the authorized client IP.

## View Firewall Logs

```powershell
docker compose exec firewall cat /var/log/ulog/firewall.log
```

## Stop the Lab

```powershell
docker compose down
```

## Limitations and Future Improvements

- This project is designed only for an authorized local Docker lab.
- The SSH service is used to validate network access; it does not include a production user-authentication setup.
- Host SSH keys are generated during image build, which is acceptable for this lab but not ideal for production.
- Log rotation and persistent log storage are not implemented.
- A future improvement could send firewall logs to a SIEM or central logging service.