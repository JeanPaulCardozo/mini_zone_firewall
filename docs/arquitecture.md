\# Arquitectura del laboratorio



```mermaid

flowchart LR

&#x20;   C\["Cliente de laboratorio"] -->|"Solicita conexión"| F\["Firewall<br/>nftables"]

&#x20;   F -->|"Tráfico permitido"| S\["Servidor protegido"]

&#x20;   F -->|"Tráfico bloqueado + log"| L\["Registro de eventos"]

