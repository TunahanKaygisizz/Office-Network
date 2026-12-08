<h1 align="center">🏢 Office Network Design</h1><p align="center">
  A medium-sized company network designed and tested with <strong>Cisco Packet Tracer</strong>.
</p><p align="center">
  <img src="https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-1598D4?logo=cisco&logoColor=white" alt="Cisco Packet Tracer" />
  <img src="https://img.shields.io/badge/Network Design-Office%20LAN-2563EB" alt="Office network design" />
  <img src="https://img.shields.io/badge/Status-Completed-2E8B57" alt="Completed" />
</p>📌 Project Overview
This project models the wired and wireless network of a medium-sized company. The network is divided into six logical sections so that each department can use its own network while still communicating with other departments when permitted.

The design uses VLANs, 802.1Q trunk links, and Router-on-a-Stick for inter-VLAN routing. Extended Access Control Lists (ACLs) are used to isolate the General Manager network from the other departments.

The topology, device configuration, addressing plan, and test evidence are documented in the attached project report.
🎯 Project Goals
- Build a structured office network for multiple departments.
- Separate department traffic with VLANs.
- Allow communication between VLANs through a router.
- Provide wired and wireless network access.
- Use ACL rules to restrict access to the General Manager network.
- Verify the design with connectivity and configuration checks.
🗺️ Network Layout
The network follows a star topology. A central switch connects the five department switches. The central switch is also connected to a Cisco 2911 router through a trunk link. The router has a separate subinterface for each VLAN.
```mermaid
flowchart TB
    R["Cisco 2911 Router"] <-->|"802.1Q trunk"| C["Central Switch"]

    C <-->|Trunk| M["Management Switch"]
    C <-->|Trunk| H["Human Resources Switch"]
    C <-->|Trunk| A["Accounting Switch"]
    C <-->|Trunk| S["Sales & Marketing Switch"]
    C <-->|Trunk| I["IT Switch"]

    M --- MD["Management devices + General Manager devices"]
    H --- HD["HR devices and Access Point"]
    A --- AD["Wired accounting devices"]
    S --- SD["Sales devices and Access Point"]
    I --- ID["IT devices, server and Access Point"]
```
The diagram is a simplified representation of the design. The complete Packet Tracer topology is available in Office-Network.pkt and in the PDF report.

🧰 Devices Used
Device	Quantity
Cisco 2911 Router	1
Switches (1 central + 5 department switches)	6
Wireless Access Points	5
Desktop computers	20
Laptops	9
Printers	5
Server	1


🧩 VLAN and IP Addressing Plan
Each department has a separate VLAN and IP subnet. IP addresses are assigned statically in this lab.
Department	VLAN ID	Network	Subnet Mask	Default Gateway
Management	10	192.168.10.0/28	255.255.255.240	192.168.10.1
Human Resources	20	192.168.10.16/28	255.255.255.240	192.168.10.17
Accounting	30	192.168.10.32/29	255.255.255.248	192.168.10.33
Sales & Marketing	40	192.168.10.48/28	255.255.255.240	192.168.10.49
IT	50	192.168.10.64/28	255.255.255.240	192.168.10.65
General Manager	60	192.168.10.80/29	255.255.255.248	192.168.10.81


The /28 subnets provide 14 usable host addresses each, while the /29 subnets provide 6 usable host addresses each.
⚙️ Main Network Features
1. VLAN Segmentation
Six VLANs are configured: five for the departments and one for the General Manager. This separates departments logically, even when devices share the same physical switching infrastructure.
2. 802.1Q Trunk Links
Trunk links connect the department switches to the central switch. The central switch also uses a trunk link to connect to the router. VLANs 10, 20, 30, 40, 50, and 60 are allowed on these links.
3. Inter-VLAN Routing — Router-on-a-Stick
The Cisco 2911 router uses one physical connection with six logical subinterfaces. Each subinterface is assigned the gateway address of its VLAN and uses 802.1Q encapsulation. This allows routing between the VLANs without requiring a separate physical router connection for every VLAN.
4. Wireless Network Access
Five access points provide wireless access for the departments that use laptops. The wireless networks are configured with WPA2-PSK security and AES encryption.
Access Point	Wireless Network (SSID)
AP-YONETIM	YONETIM_WIFI
AP-IK	IK_WIFI
AP-SATIS	SATIS_WIFI
AP-BILGIISLEM	BILGI_ISLEM_WIFI
AP-GENELMUDUR	GENEL_MUDUR_WIFI


The Accounting department uses a wired connection in this design.
5. ACL-Based Network Isolation
The General Manager devices are connected physically to the Management department switch but assigned to VLAN 60. This keeps them in a separate logical network.

Two Extended ACLs are used:
ACL	Purpose
DEPT_TO_GM	Blocks other department networks from accessing the General Manager network.
GM_ISOLATION	Blocks the General Manager network from accessing the other department networks.


The design keeps the General Manager network isolated in both directions while allowing the other departments to communicate with one another, as described in the project report.
✅ Verification and Tests
The project report documents checks for the following:
- Gateway reachability for all six VLANs.
- Communication between department networks.
- Wired desktop connectivity.
- Wireless laptop connectivity.
- Access to printers and the IT department server.
- Trunk link status and allowed VLANs.
- ACL behavior and General Manager network isolation.
The PDF report includes screenshots of the topology, router interfaces, trunk status, wireless settings, ACL configuration, and ping tests.
📁 Repository Contents
office-network-packet-tracer/
├── README.md
├── Office-Network.pkt
└── Office-Network-Report.pdf
File	Description
Office-Network.pkt	The Cisco Packet Tracer project file.
Office-Network-Report.pdf	The project report, including topology and configuration/test screenshots.
README.md	Project overview, network plan, and key design details.


▶️ How to Open the Project
1. Install and open Cisco Packet Tracer.
2. Download or clone this repository.
3. Open Office-Network.pkt in Packet Tracer.
4. Select devices to inspect their configurations and connections.
5. Open Office-Network-Report.pdf for the full explanation and supporting screenshots.
📚 Topics Practiced
- VLAN creation and port assignment
- IPv4 addressing and subnetting
- IEEE 802.1Q trunk configuration
- Router subinterfaces and inter-VLAN routing
- Wireless access point configuration
- Extended ACL configuration and traffic filtering
- Basic network connectivity testing with ping
🔐 Security Note
This repository is intended for educational and simulation purposes. The PDF copy has been prepared for public sharing with the student number and visible wireless passwords removed. However, configurations inside a Packet Tracer file may still be inspected. Treat all credentials in the .pkt file as lab-only values and never reuse them on a real network.
👤 Author
Selami Tunahan Kaygısız
Computer Engineering Student — Marmara University
<p align="center">
  <sub>Designed and documented as a computer networking lab project using Cisco Packet Tracer.</sub>
</p>
