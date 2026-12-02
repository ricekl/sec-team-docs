# Arkitektur

## Virtualbox inställningar

Här är inställningar som vi använder för våra virituella maskiner

### NatNetwork

Under installation så sitter våra virituella maskiner på vanligt NAT för att ha bra åtkomst till internet.<br>
Efter installation så sitter våra virituella maskiner på en NatNetwork med dessa inställningar:

Namn:NatNetwork<br>
IPv4 Prefix: 192.168.50.0/24<br>
Enable DHCP: false<br>
Enable IPv6: false<br>
<br>
Port Forwarding (detta om man använder 192.168.50.30 som IP adress för Ubuntu servern):

| Name | Protocol | Host IP   | Host Port | Guest IP      | Guest Port |
|------|----------|-----------|-----------|---------------|------------|
| SSH  | TCP      | 127.0.0.1 | 2222      | 192.168.50.30 | 22         |
| HTTP | TCP      | 127.0.0.1 | 8080      | 192.168.50.30 | 80         |

### Linux Server

Operativsystem: Ubuntu Server 26.04.1<br>
Base memory: 2048 MB under installation, 1024 MB efter installation<br>
Processors: 2<br>
Network: Default NAT under installation, Nat Network efter installation<br>

### Windows Server

Operativsystem: Widows Server 2025 Standard Evaluation (Desktop Experience)<br>
Base memory: 4096 MB under installation, 3072 MB efter installation<br>
Processors: 2<br>
Network: Default NAT under installation, Nat Network efter installation<br>