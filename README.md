# Secure Computing & Network Laboratory

## 1. Laboratory Requirements

- Local LLM Hosting
- AI Model Development & Testing
- GPU Computing
- Network Devices & Routing
- Network Simulation
- Virtualization
- Containerization
- Internal Social Network
- Internal Git Repository
- Knowledge Management
- Research Documentation
- Centralized Storage
- Backup & Recovery
- Infrastructure Monitoring
- High Availability

## 2. AI & GPU Servers

### 2.1. AI Server Type A — NVIDIA A100

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server | HPE ProLiant DL380 Gen11 8SFF CTO | 1 | 5 |
| CPU | Intel Xeon Silver 4410Y 12-Core | 2 | 10 |
| RAM | 32GB DDR5 ECC RDIMM | 16 | 80 |
| GPU | HPE NVIDIA A100 80GB PCIe | 2 | 10 |
| OS SSD | 960GB Enterprise SSD | 2 | 10 |
| RAID Controller | HPE Smart Array compatible with Gen11 | 1 | 5 |
| NIC | HPE 10/25GbE Dual-Port SFP28 | 1 | 5 |
| PSU | HPE Redundant Hot-Plug PSU | 2 | 10 |
| GPU Power Kit | HPE P39102-B21 — verify quantity | TBD | TBD |
| Fan Kit | HPE P48820-B21 — verify compatibility | 1 | 5 |
| PCIe Riser | HPE GPU-compatible riser | 1 set | 5 sets |
| Rack Rail | HPE DL380 Gen11 | 1 set | 5 sets |
| iLO | HPE iLO Advanced | 1 | 5 |

- Proposed GPU part number: `R9P49C`
- Proposed GPU memory per server: 160GB
- System RAM per server: 512GB
- Total GPU memory: 800GB

### 2.2. AI Server Type B — NVIDIA H100

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server | HPE ProLiant DL380 Gen11 8SFF CTO | 1 | 5 |
| CPU | Intel Xeon Silver 4410Y 12-Core | 2 | 10 |
| RAM | 32GB DDR5 ECC RDIMM | 16 | 80 |
| GPU | HPE NVIDIA H100 80GB PCIe | 2 | 10 |
| OS SSD | 960GB Enterprise SSD | 2 | 10 |
| RAID Controller | HPE Smart Array compatible with Gen11 | 1 | 5 |
| NIC | HPE 10/25GbE Dual-Port SFP28 | 1 | 5 |
| PSU | HPE Redundant Hot-Plug PSU | 2 | 10 |
| GPU Power Kit | HPE P56072-B21 — verify quantity | TBD | TBD |
| Fan Kit | HPE P48820-B21 — verify compatibility | 1 | 5 |
| PCIe Riser | HPE GPU-compatible riser | 1 set | 5 sets |
| Rack Rail | HPE DL380 Gen11 | 1 set | 5 sets |
| iLO | HPE iLO Advanced | 1 | 5 |

- Proposed GPU part number: `R9S41C`
- Proposed GPU memory per server: 160GB
- System RAM per server: 512GB
- Total GPU memory: 800GB

**Purchase hold:** The supplier must validate the exact chassis,
CPU, RAM population, GPU count, risers, power cables, PSU capacity
and cooling requirements for both server configurations.

## 3. Virtualization Servers

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server | HPE ProLiant DL380 Gen10 | 1 | 10 |
| CPU | Intel Xeon Gold 6242 16-Core | 2 | 20 |
| RAM | 32GB DDR4 ECC RDIMM | 8 | 80 |
| OS SSD | 960GB Enterprise SSD | 2 | 20 |
| Data SSD | 3.84TB Enterprise SSD | 2 | 20 |
| RAID Controller | HPE Smart Array P408i-a | 1 | 10 |
| NIC | HPE 640SFP28 Dual-Port 25GbE | 1 | 10 |
| PSU | HPE Redundant Hot-Plug PSU | 2 | 20 |
| Rack Rail | HPE DL380 Gen10 | 1 set | 10 sets |
| iLO | HPE iLO Advanced | 1 | 10 |

### Virtualization Capacity

- Physical Servers: 10
- Physical CPU Cores: 320
- Total RAM: 2560GB
- Raw Data SSD Capacity: 76.8TB
- Hypervisor: Proxmox VE / VMware vSphere

## 4. Core Network Infrastructure

### 4.1. Core Switches

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Core Switch | Arista 7050SX3-48YC8 | 2 |
| Server Port | 1/10/25GbE SFP28, 48 per switch | Included |
| Uplink Port | 40/100GbE QSFP, 8 per switch | Included |
| Redundant PSU | Matching manufacturer PSU | 4 |
| Rack Mount Kit | Compatible rack kit | 2 sets |
| Manufacturer Support | Support entitlement | 2 |

### 4.2. Access Switches

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Access Switch | 48-Port Managed Gigabit Ethernet | 2 |
| Uplink | Minimum 4 × 10GbE SFP+ per switch | Included |
| Rack Mount Kit | Compatible | 2 sets |

### 4.3. Laboratory Network Devices

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Laboratory Router | Cisco ISR 4331 | 6 |
| Laboratory Switch | Cisco Catalyst 2960-X 24-Port | 6 |
| Console Cable | Compatible with selected Cisco devices | 6 |
| USB Console Adapter | USB to Serial | 6 |
| Training Rack | Dedicated network equipment rack | 3 |
| Patch Panel | Cat6A 24-Port | 6 |

### 4.4. Central Connectivity

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Core Router | MikroTik CCR2116-12G-4S+ | 1 |
| Management Switch | 48-Port Gigabit Ethernet | 1 |
| Internet Connection | Starlink / Institutional Internet | 1 |
| Internet Backup | Independent ISP Connection | 1 |
| Network Gateway | Enterprise appliance | 1 |

### 4.5. Network Cabling

| Equipment | Specification | Quantity |
|---|---|---:|
| DAC Cable | 25GbE SFP28, 1–3m | 40 |
| Spare DAC | 25GbE SFP28 | 4 |
| DAC Cable | 10GbE SFP+ | 10 |
| Optical Transceiver | 25GBASE-SR SFP28 | 12 |
| Optical Transceiver | 10GBASE-SR SFP+ | 12 |
| Fiber Patch Cord | OM4 LC-LC Duplex | 20 |
| Ethernet Cable | Cat6A | 100 |
| Patch Panel | Cat6A 48-Port | 4 |
| Cable Management | Horizontal / Vertical | 12 |
| Rack Label | Equipment identification | 1 set |

**Purchase hold:** Confirm the exact NIC, switch, DAC and
transceiver part numbers at both ends of every connection.
The core router has 10GbE SFP+ uplinks, not 25GbE SFP28.

## 5. Storage Infrastructure

| Equipment | Specification | Quantity |
|---|---|---:|
| Main NAS | Synology RackStation RS3621xs+ | 1 |
| Backup NAS | Synology RackStation RS3621xs+ | 1 |
| Enterprise HDD | 16TB CMR, NAS-compatible | 16 |
| Spare HDD | 16TB CMR, NAS-compatible | 2 |
| Expansion Unit | Synology RX1217 | 1 |
| Expansion HDD | 16TB CMR, compatible | 12 |
| Enterprise NVMe SSD | 3.84TB | 4 |
| NVMe Host Adapter | Compatible PCIe adapter | 1 |
| NAS Network Interface | 10GbE | 2 sets |
| Backup Software | Backup & Recovery | 1 set |

### Storage Capacity

| Storage | Raw Capacity | RAID 6 Capacity |
|---|---:|---:|
| Main NAS | 128TB | 96TB |
| Backup NAS | 128TB | 96TB |
| Expansion Unit | 192TB | 160TB |
| Virtualization SSD | 76.8TB | Depends on RAID |

Capacities exclude filesystem overhead and snapshots.
TB denotes decimal terabytes.

**Purchase hold:** Confirm the exact HDD models, expansion
unit, NVMe installation method and network adapters against
the Synology compatibility list.

## 6. Workstations

| Equipment | Specification | Quantity |
|---|---|---:|
| Workstation | Intel Core i7 / AMD Ryzen 7 | 15 |
| RAM | 32GB DDR5 | 15 sets |
| SSD | 1TB NVMe | 15 |
| Monitor | 27-inch QHD IPS | 15 |
| Keyboard | Wired | 15 |
| Mouse | Wired | 15 |
| Headset | USB | 15 |
| UPS | Workstation UPS | 15 |
| Ethernet Cable | Cat6A | 15 |

## 7. Rack Infrastructure

| Equipment | Specification | Quantity |
|---|---|---:|
| Server Rack | 42U, 1200mm depth | 3 |
| Network Rack | Dedicated training rack | 3 |
| Rack PDU | Metered, A/B power distribution | 6 |
| Rack Shelf | Heavy Duty | 6 |
| Rack Fan | Compatible ventilation | 6 |
| Grounding Kit | Rack grounding | 3 |
| Cable Manager | Horizontal / Vertical | 12 |
| Blanking Panel | 1U / 2U | 30 |
| Temperature Sensor | Rack monitoring | 3 |
| Humidity Sensor | Environmental monitoring | 3 |
| Smoke Detector | Server room compatible | 3 |

## 8. Power & Cooling

| Equipment | Specification | Quantity |
|---|---|---:|
| UPS | Online Double Conversion, modular | 3 |
| Battery Module | Extended runtime | 3 sets |
| Cooling System | Dedicated Server Room AC | 2 |
| Electrical Panel | Dedicated Server Room | 1 |
| Grounding System | Protective Earth | 1 |
| Environmental Monitor | Temperature / Humidity | 1 |
| Fire Suppression | Data Center Compatible | 1 |

### Power Requirements

- Dual redundant PSU for all servers
- Independent A/B power distribution
- Dedicated electrical circuits
- Dedicated server room cooling
- UPS sizing based on full configured load
- Electrical and thermal assessment before installation

UPS capacity, battery runtime, PDU ratings and cooling capacity
must be calculated from the final equipment configuration.

## 9. Laboratory Tools

| Equipment | Quantity |
|---|---:|
| Network Patch Cable | 50 |
| Network Cable Tester | 3 |
| Cable Crimping Tool | 3 |
| RJ45 Connector | 200 |
| Fiber Cleaning Kit | 2 |
| Fiber Patch Cord | 20 |
| Console Cable | 6 |
| USB to Serial Adapter | 6 |
| Label Printer | 1 |
| Label Tape | 10 |
| Precision Tool Kit | 3 |
| ESD Wrist Strap | 6 |
| Spare Power Cable | 20 |
| Spare DAC Cable | 4 |
| Digital Multimeter | 2 |
| Equipment Trolley | 1 |

## 10. Software & Services

| Software / Service | Purpose |
|---|---|
| Ubuntu Server LTS | Server Operating System |
| Debian | Linux Laboratory |
| Proxmox VE | Virtualization |
| VMware vSphere | Virtualization |
| Docker | Containerization |
| Kubernetes | Container Orchestration |
| GitLab | Source Code Management |
| GitLab Runner | CI/CD |
| JupyterLab | AI Research |
| PyTorch | Deep Learning |
| CUDA Toolkit | GPU Computing |
| NVIDIA Container Toolkit | GPU Containers |
| vLLM | Local LLM Serving |
| Ollama | Local LLM |
| Open WebUI | Internal AI Interface |
| PostgreSQL | Database |
| Redis | Caching |
| MinIO | Object Storage |
| Nextcloud | File Sharing |
| Mattermost | Internal Social Network |
| Wiki.js | Knowledge Management |
| BookStack | Documentation |
| Grafana | Monitoring |
| Prometheus | Metrics |
| Zabbix | Infrastructure Monitoring |
| GNS3 | Network Simulation |
| EVE-NG | Network Simulation |
| Ansible | Infrastructure Automation |
| Nginx | Web Server |
| Moodle | Educational Platform |

## 11. Furniture & Facilities

| Equipment | Quantity |
|---|---:|
| Computer Desk | 15 |
| Ergonomic Chair | 15 |
| Instructor Desk | 1 |
| Whiteboard | 2 |
| Projector | 1 |
| Projection Screen | 1 |
| Presentation Display | 1 |
| Network Training Table | 3 |
| Equipment Cabinet | 3 |
| Storage Cabinet | 2 |
| Meeting Table | 1 |
| Meeting Chair | 8 |

## 12. Spare Parts

| Equipment | Quantity |
|---|---:|
| Enterprise SSD | 4 |
| Enterprise HDD | 2 |
| ECC DDR4 RAM | 4 |
| ECC DDR5 RAM | 4 |
| Server PSU | 4 |
| Server Fan | 6 |
| 25GbE Network Adapter | 2 |
| SFP28 Transceiver | 4 |
| SFP+ Transceiver | 4 |
| DAC Cable | 4 |
| Cat6A Cable | 20 |
| GPU Power Cable | 2 |

## 13. Hardware Compatibility Matrix

| Component | Required Compatibility |
|---|---|
| NVIDIA A100 80GB PCIe | DL380 Gen11, approved GPU configuration |
| NVIDIA H100 80GB PCIe | DL380 Gen11, approved GPU configuration |
| Intel Xeon Silver 4410Y | DL380 Gen11 |
| Intel Xeon Gold 6242 | DL380 Gen10 |
| DDR5 ECC RDIMM | Gen11 memory configuration |
| DDR4 ECC RDIMM | Gen10 memory configuration |
| 25GbE SFP28 NIC | Server PCIe slot and core switch |
| 25GbE DAC | NIC and core switch |
| 10GbE SFP+ | Compatible 10GbE ports |
| OM4 LC-LC | Compatible SR transceivers |
| Enterprise SSD | Compatible RAID controller and backplane |
| Enterprise HDD | NAS / expansion unit compatibility list |
| RX1217 | Compatible Synology NAS |
| GPU Power Kit | Specific GPU and server |
| Rack Rail | Specific server generation |
| PSU | Server configuration and PDU |

## 14. Final Hardware Summary

| Equipment | Quantity |
|---|---:|
| HPE DL380 Gen11 | 10 |
| HPE DL380 Gen10 | 10 |
| NVIDIA A100 80GB PCIe | 10 |
| NVIDIA H100 80GB PCIe | 10 |
| Total GPU Memory | 1600GB |
| Total Server RAM | 7680GB |
| Total Physical CPU Cores | 560 |
| Core Switch | 2 |
| Access Switch | 2 |
| Lab Switch | 6 |
| Lab Router | 6 |
| Core Router | 1 |
| Management Switch | 1 |
| Network Gateway | 1 |
| Main NAS | 1 |
| Backup NAS | 1 |
| NAS Expansion Unit | 1 |
| Workstation | 15 |
| Server Rack | 3 |
| Training Rack | 3 |
| Enterprise UPS | 3 |
| Rack PDU | 6 |

## 15. Official Hardware References

- [HPE DL380 Gen11 QuickSpecs](https://www.hpe.com/int/en/collaterals/collateral.a50004307enw.html)
- [HPE DL380 Gen10 QuickSpecs](https://www.hpe.com/psnow/doc/a00008180enw)
- [NVIDIA A100](https://www.nvidia.com/en-us/data-center/a100/)
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)
- [HPE QuickSpecs](https://www.hpe.com/info/qs)
- [Synology Compatibility List](https://www.synology.com/en-global/compatibility)

## 16. Procurement Acceptance Criteria

The supplier must provide:

- Complete Bill of Materials (BOM)
- Exact manufacturer part numbers
- Server configuration validation
- GPU and PCIe riser compatibility confirmation
- GPU power cable compatibility confirmation
- CPU and RAM compatibility confirmation
- NIC and switch compatibility confirmation
- DAC and transceiver compatibility confirmation
- NAS and HDD compatibility confirmation
- RAID controller and SSD compatibility confirmation
- Power consumption calculation
- UPS capacity calculation
- Cooling capacity calculation
- Rack layout
- Warranty and support documentation
- Factory integration
- Hardware acceptance testing

All equipment must be delivered as a complete,
compatible and operational infrastructure.

**Order status: Pending supplier validation.**
## 17. Presentation & Collaboration Equipment

| Equipment | Quantity | Minimum Specifications / Requirements |
|---|---:|---|
| Video Projector | 1 | 4K UHD, 4,000 ANSI lumens or higher, HDMI |
| Motorized Projection Screen | 1 | 120–150 inches, 16:9 |
| Large Display | 1 | 85-inch 4K UHD, HDMI, wall-mount compatible |
| Group Display | 3 | 55-inch 4K UHD, one per group |
| Wireless Presentation System | 3 | Windows, Linux and macOS compatibility |
| Conference Camera | 1 | 4K, USB connectivity |
| Conference Speakerphone | 1 | USB, echo cancellation |
| Whiteboard | 3 | One per group |
| Main Whiteboard | 1 | Large magnetic whiteboard |
| HDMI / USB-C Adapter Kit | 3 | USB-C video output, HDMI, DisplayPort |
| Presentation Remote | 2 | USB receiver, slide control |
| Display Mounting Kit | 4 | Rated for display weight and VESA pattern |

## 18. Printing & Document Management

| Equipment | Quantity | Minimum Specifications / Requirements |
|---|---:|---|
| Color Multifunction Printer | 1 | A4/A3, print, scan, copy, duplex, Ethernet |
| Monochrome Laser Printer | 1 | A4, duplex, Ethernet |
| Document Scanner | 1 | Duplex scanning, automatic document feeder |
| Paper Shredder | 1 | Cross-cut, suitable for shared office use |
| Paper Cutter | 1 | Office document finishing |
| Laminator | 1 | A3/A4 |
| Binding Machine | 1 | A4 document binding |
| Printer Paper | 20 packs | A4, 80 gsm |
| A3 Printer Paper | 5 packs | A3, 80 gsm |
| Spare Toner & Consumables | 2 sets | Compatible with selected printers |
| Stationery Kit | 15 | Notebooks, pens, folders and writing supplies |
| Whiteboard Supplies | 3 sets | Markers, erasers and cleaning supplies |

## 19. Furniture & Ergonomics

| Equipment | Quantity | Minimum Specifications / Requirements |
|---|---:|---|
| Workstation Desk | 15 | Minimum 140 × 70 cm |
| Ergonomic Office Chair | 15 | Adjustable height, lumbar support |
| Group Collaboration Table | 3 | Seating for 5 people |
| Collaboration Chair | 15 | For group tables |
| Instructor Desk | 1 | Presentation workstation |
| Instructor Chair | 1 | Adjustable ergonomic chair |
| Personal Locker | 15 | Lockable individual storage |
| Equipment Storage Cabinet | 3 | Lockable, adjustable shelves |
| Monitor Arm | 15 | Compatible with selected workstation monitors |
| Cable Management Kit | 15 | Under-desk cable trays and organizers |
| Desk Power Module | 15 | Grounded outlets, compatible with local mains |
| Coat Rack | 2 | Shared use |

## 20. Kitchenette & Welfare Equipment

| Equipment | Quantity | Minimum Specifications / Requirements |
|---|---:|---|
| Automatic Coffee Machine | 1 | Bean-to-cup, automatic cleaning |
| Electric Kettle | 2 | Automatic shutoff |
| Refrigerator | 1 | 200–300 L, shared use |
| Microwave Oven | 1 | 25–30 L |
| Water Dispenser | 1 | Hot and cold water |
| Water Filter System | 1 | Compatible with local water supply |
| Coffee Grinder | 1 | Optional if not integrated into coffee machine |
| Toaster | 1 | Automatic shutoff |
| Dish Drying Rack | 1 | Shared kitchenette |
| Reusable Mug | 20 | Dishwasher-safe |
| Glass & Cutlery Set | 20 sets | Shared use |
| Food Storage Container | 15 | Reusable |
| Kitchen Cabinet | 2 | Food and utensil storage |
| Breakroom Table | 2 | Seating for 6–8 people each |
| Breakroom Chair | 15 | Shared use |
| Waste & Recycling Bins | 3 | Separate waste streams |
| Cleaning Supplies | 1 set | Surface cleaner, towels and waste bags |

## 21. Comfort, Lighting & Environment

| Equipment | Quantity | Minimum Specifications / Requirements |
|---|---:|---|
| Air Conditioning System | As required | Sized by HVAC engineer for room heat load |
| Air Purifier | 2 | HEPA filtration, sized for room area |
| Adjustable Desk Lamp | 15 | Low-glare LED lighting |
| Ceiling Lighting System | As required | Low-flicker, suitable for computer work |
| Window Blinds | As required | Glare reduction and projector visibility |
| Wall Clock | 2 | Main lab and breakroom |
| Temperature & Humidity Monitor | 3 | Lab, server room and breakroom |
| Acoustic Panels | As required | Reduce noise and reverberation |
| First Aid Kit | 2 | Accessible locations |
| Fire Extinguisher | As required | Type and placement approved by facilities |
| Emergency Exit Sign | As required | Compliant with local regulations |
| Cleaning Equipment | 1 set | Vacuum cleaner, mop and cleaning supplies |

## 22. Additional Procurement & Compatibility Requirements

Before placing the final purchase order:

- Confirm that all projectors, displays and presentation systems
  support the selected workstations and operating systems.
- Verify HDMI, DisplayPort and USB-C connectivity end to end.
- Confirm VESA mounting patterns and mounting weight limits.
- Verify printer and scanner support on Linux and Windows.
- Confirm printer consumable availability and purchase spare supplies.
- Verify electrical voltage, plug type, grounding and circuit capacity.
- Include mounting brackets, cables, adapters and installation labor.
- Place the kitchenette outside the server room and equipment area.
- Include ventilation and cooling requirements in the facility design.
- Confirm warranty, maintenance and local service availability.
- Request a consolidated bill of materials with exact model numbers,
  quantities, accessories and manufacturer part numbers.

## 23. Starlink Internet Connectivity

| Equipment | Quantity | Minimum Specifications / Requirements |
|---|---:|---|
| Complete Starlink Kit | 1 | Satellite dish, compatible router, power supply, power cable, dish-to-router cable, and mounting hardware |
| Ethernet Adapter | 1 | Required only if not integrated into the selected Starlink model |
| Outdoor Mounting Kit | 1 | Compatible with the selected dish and installation site |
| Weatherproof Cable Entry Kit | 1 | Suitable for outdoor-to-indoor cable routing |

### Procurement Requirements

- Confirm Starlink service availability and legal authorization at the university site.
- Include all cables and accessories required for installation.
- Verify Ethernet connectivity to the laboratory's core router.
- Include installation, activation, and subscription costs in the procurement plan.
- Confirm that the selected kit and accessories are mutually compatible.No purchase order may be issued until the supplier
confirms the complete BOM and system compatibility in writing.
