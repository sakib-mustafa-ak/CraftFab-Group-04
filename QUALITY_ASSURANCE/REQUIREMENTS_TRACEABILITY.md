# Coursework requirement traceability

Status reflects the copied artifacts and visible evidence, not a fresh execution of the saved `.pkt`.

| ID | Official requirement | Submission artifact / evidence | Status | Outstanding issue |
|---|---|---|---|---|
| R01 | Eight connected locations and labeled Packet Tracer topology | `01_CraftFab_Group_04.pkt`; `02_Network_Topology.png`; evidence `01_Topology/` | PARTIALLY VERIFIED | Earlier file opened; current submission `.pkt` changed and needs reopening |
| R02 | Use distance table to justify shortest connections | `06_Project_Report.pdf` section 1; topology | VERIFIED | Mathematical claim shown in report; runtime route choice separately tested |
| R03 | Redundant route after primary link failure | evidence `05_Failover/`; report section 5 | PARTIALLY VERIFIED | Recorded Berlin–Hamburg failover only; other individual links not exercised |
| R04 | VLSM, efficient LAN/WAN allocation | `03_VLSM_Tree_and_Calculations.pdf`; `04_IP_Address_Table.xlsx` | VERIFIED | Calculations and boundaries visually checked |
| R05 | Static IP at Berlin and Hamburg | evidence `03_DHCP_and_Static_IP/`; workbook | PARTIALLY VERIFIED | Screenshots show selected clients; saved `.pkt` not reopened |
| R06 | DHCP at six named branches | evidence `03_DHCP_and_Static_IP/`, `02_Routing/`; workbook | PARTIALLY VERIFIED | Client and binding screenshots exist; full current leases not rerun |
| R07 | At least two end devices per location | topology diagram and `.pkt` | PRESENT BUT NOT INDEPENDENTLY TESTED | Diagram shows two PCs per site; confirm saved file |
| R08 | Berlin web portal with exact URL and message | evidence `06_DNS_and_Web/`; report section 4 | PARTIALLY VERIFIED | Recorded remote page; no fresh Packet Tracer run |
| R09 | Berlin DNS service | evidence `06_DNS_and_Web/`; report section 4 | PARTIALLY VERIFIED | DNS record and lookup captures exist |
| R10 | Berlin–Hamburg two-way email | evidence `07_Email/`; report section 4 | PARTIALLY VERIFIED | Inbox screenshots exist; no fresh send/receive |
| R11 | Berlin and Hamburg printers | evidence `08_Printers/`; topology | PARTIALLY VERIFIED | Network reachability shown; physical printing not claimed |
| R12 | Leipzig queue portal with exact URL and message | evidence `06_DNS_and_Web/`; report section 4 | PARTIALLY VERIFIED | Recorded remote page; no fresh run |
| R13 | Specific static routing | `05_Router_Configurations.txt`; evidence `02_Routing/` | PARTIALLY VERIFIED | Commands reconstructed, not exported |
| R14 | Dynamic routing | `05_Router_Configurations.txt`; evidence `02_Routing/` | PARTIALLY VERIFIED | Recorded OSPF tables and neighbors |
| R15 | Floating static backup and route-table verification | evidence `05_Failover/`, `02_Routing/`; report section 5 | PARTIALLY VERIFIED | Recorded AD 5 activation and AD 1 restoration |
| R16 | No router default route for branch exchange | commands and recorded routing tables | PARTIALLY VERIFIED | Saved configuration not independently inspected |
| R17 | Four named ping pairs | evidence `04_Connectivity/`; report section 6 | PARTIALLY VERIFIED | Recorded screenshots, no fresh retest |
| R18 | Every branch to every other branch | evidence `04_Connectivity/`; workbook matrix | PARTIALLY VERIFIED | Report says 56 directional tests; exact endpoint attribution needs review |
| R19 | Screenshots of web, DNS, DHCP, email, failover | `08_Testing_Evidence/` and index | VERIFIED | 86 valid files indexed; interpretation limited to visible captures |
| R20 | Report explaining design and routing | `06_Project_Report.pdf` | VERIFIED | Students must review wording and claims |
| R21 | Router command list and IP table | `05_Router_Configurations.txt`; `04_IP_Address_Table.xlsx` | VERIFIED | Command list is reconstructed reference |
| R22 | Short demonstration video | `07_Demonstration_Video.mp4` | PRESENT BUT NOT INDEPENDENTLY TESTED | MP4 exists and decodes; content review pending |
| R23 | Submission-ready Packet Tracer file | `01_CraftFab_Group_04.pkt` | PRESENT BUT NOT INDEPENDENTLY TESTED | Current submission copy changed after prior opening |
