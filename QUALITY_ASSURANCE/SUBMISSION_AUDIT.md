# CraftFab Group 04 — submission audit

9 December 2026. The official coursework brief in `ORIGINAL_FILES/Coursework_Brief/` governs requirements. The later organization brief supplied the group identity and packaging instructions. I did not edit the finalized report or the Packet Tracer network.

## Result

The 9 December audit found all required non-video artifact classes. As of 11 December, `07_Demonstration_Video.mp4` is also present and decodes as a 234.58-second video. Its content and the current saved `.pkt` behavior have not been independently compared with all coursework requirements.

## Integrity checks

- The submission `.pkt` currently hashes to `8b55d44ae96bd055d50da5a752ef90685ae76509e30e5df9e7d44dd1f1db0fdd`. It changed after the earlier audit, when it matched standalone `CraftFab.pkt` (`58e52d79a1289ec4e278847438e3661663a3c61936a992d1f38c23d0e3ed46a9`). This VLSM replacement did not modify either `.pkt`; the cause and effect of that intervening change are unverified.
- The earlier `.pkt` in the documentation archive differs: `a3cf41b678f3b67301f687ad7f5809cdf9edc2b7ab1b04929ee4ca7cbffdb985`. The standalone file has a later modified timestamp (18:23 versus 11:55 on 9 December). I selected the later standalone copy and preserved the archived version in `ORIGINAL_FILES/Original_Archives/`. I opened the submission copy in Packet Tracer 8.2.1 and observed the labeled eight-site topology. I did not compare runtime behavior with the archived version.
- 86 original screenshots were found; 86 were copied. Every copied screenshot matches its source SHA-256. No exact duplicate screenshot hashes were found. `ffprobe` decoded all 86 image files. The index has 86 entries and every relative path resolves.
- The final report is a readable, unencrypted seven-page A4 PDF. I visually inspected all seven pages. The replacement VLSM PDF is a readable five-page PDF; I visually inspected all five pages, including LAN calculations, WAN allocations, and both subnet trees. Its submission copy matches the new source SHA-256 `1508b5006a52a6590db9dc09a0a1d3d0cb802c68d7063ea7612fe0bb5b4cbc53`. The topology PNG was converted from the final labeled topology WebP without cropping; the WebP original remains in the evidence folder.
- The XLSX is a valid Office ZIP container with six worksheets: LAN allocation, WAN allocation, Device addresses, DHCP pools, Ping evidence, Connectivity matrix. Its internal claims and PC-to-PC attribution were not independently reconciled cell by cell against the simulator.
- Router commands are readable and include the two next-hop-only Berlin static routes and corrected Bremen DHCP exclusion. The file explicitly identifies itself as a reconstruction from instructions and screenshots, not an exported running configuration.
- The video was added after this audit and is a nonempty, decodable MP4; it was not created by this organization workflow. `SUBMISSION` contains no report drafts, preparation guide, prompt, or source script.

## Report review

The final PDF cover has the correct title, CSE 312 course, CSE department, 59th batch, F section, Group 4, all three supplied names and IDs, and 9 December 2026 submission date. There is no draft watermark or visible personal-information placeholder. It explains the 179 km ring, VLSM, DHCP/static addressing, OSPF and static routes, DNS/HTTP/email/printers, failover, and limitations. Screenshots and tables are readable in the rendered pages. Its section 6 references companion filenames from the earlier preparation package; the renamed submission files are identifiable by subject, and this audit supplies their new names. The report remains untouched under the instruction not to rewrite it.

## Evidence limits and issues

1. **Major:** An earlier submission `.pkt` opened and displayed the topology in Packet Tracer, but the submission copy has since changed. Its current contents and final configuration, primary Berlin–Hamburg link state, services and failover were not retested. The difference from the standalone and archived binaries cannot be explained from hashes alone. The students should confirm the current saved-state functions during the video recording.
2. **Major:** The required demonstration video is absent by instruction. Add the genuine recording before compression.
3. **Moderate:** The report is a finalized PDF, but the only editable DOCX found is an older draft; it is kept under `STUDENT_PREPARATION/Editable_Report/`. Do not treat it as the source of the final PDF.
4. **Moderate:** Screenshots show recorded test states, including routing, services and failover. Opening the current saved `.pkt` confirms file readability and topology only; it does not prove the recorded behavior will reproduce. The report itself states this limit.
5. **Minor:** The report's companion references use old names (`CraftFab_VLSM_Tree.pdf`, `CraftFab_IP_Address_Table.xlsx`, `CraftFab_Router_Configurations.txt`, `Verification_Evidence/`). Their submission equivalents are numbered `03`, `04`, `05`, and `08_Testing_Evidence/`.
6. **Minor:** `Evidence_Index.csv` records file presence and cautious descriptions; it is not a substitute for opening every screenshot and confirming every command output. Some historical failure screenshots are correctly kept in `10_Troubleshooting/`.

## Preservation

All source files remain in `C:\Users\sakib\Downloads\CN pro`. The original ZIP was copied intact. The archived `.pkt` was separately preserved for comparison. No source was removed or altered.
