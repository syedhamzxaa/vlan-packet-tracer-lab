# VLAN-Segmented Office LAN (Cisco Packet Tracer)

Open-ended lab for **Data Communication and Computer Networks Lab** (6th semester, Spring 2026), done as a group of two.
The task was to design a switched LAN for an office with four departments and keep them separated with VLANs.
The full write-up (design, implementation, performance analysis, alternative solution) is in [`docs/vlan-lab-report.pdf`](docs/vlan-lab-report.pdf).

## Design
- **Topology:** extended star, 11 PCs on two Cisco Catalyst 2960 switches, joined by an 802.1Q trunk
- **Inter-VLAN routing:** one Cisco 1941 router using router-on-a-stick (one physical interface split into four subinterfaces)
- **Subnets:** a /28 for each VLAN (14 usable hosts is enough for at most four hosts per department)

| VLAN | Name | Network | Gateway |
|------|------|---------|---------|
| 10 | Management | 192.168.10.0/28 | 192.168.10.1 |
| 20 | Accounts | 192.168.20.0/28 | 192.168.20.1 |
| 30 | Sales | 192.168.30.0/28 | 192.168.30.1 |
| 40 | IT Support | 192.168.40.0/28 | 192.168.40.1 |

## Files
- `vlan-lab.pkt` - the Packet Tracer project
- `docs/vlan-lab-report.pdf` - the lab report

## How to open
Open `vlan-lab.pkt` in Cisco Packet Tracer (free with a Cisco Networking Academy account). The device configurations are saved inside the file; the commands are also listed in the report (VLAN creation, access ports, trunks and the subinterfaces).
