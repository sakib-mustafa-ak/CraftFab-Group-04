# CraftFab · Shared 3D Printing Workshop Network

CraftFab is a Cisco Packet Tracer network for eight fictional workshop locations, prepared for the CSE 312 Computer Networks Lab group project. The design uses a 179 km modeled WAN ring, VLSM within `10.0.0.0/16`, static addresses at Berlin and Hamburg, DHCP at the other six sites, OSPF routing, and a floating static route for the Berlin–Hamburg link. Packet Tracer services include DNS, two web pages, email, and network printers.

The [submission folder](SUBMISSION/) contains the Packet Tracer project, topology, VLSM calculations, IP address workbook, router commands, report, demonstration video, and indexed screenshots. The [evidence index](SUBMISSION/08_Testing_Evidence/Evidence_Index.csv) links each captured image. The [audit](QUALITY_ASSURANCE/SUBMISSION_AUDIT.md) distinguishes recorded evidence from checks performed on the saved project file.

## Screenshots

**Labeled eight-site topology**

![Eight-site CraftFab network topology](SUBMISSION/02_Network_Topology.png)

**Workshop portal opened from Hamburg**

![CraftFab portal open in Packet Tracer from a Hamburg PC](SUBMISSION/08_Testing_Evidence/06_DNS_and_Web/091858_Berlin_portal_remote_access.webp)

**Backup-path ping captured during failover**

![Berlin PC ping results during the recorded backup-path test](SUBMISSION/08_Testing_Evidence/05_Failover/114911_Backup_ping_zero_loss.png)

The screenshots document recorded simulator tests. They do not establish that every function was independently rerun from the current saved `.pkt` file.
