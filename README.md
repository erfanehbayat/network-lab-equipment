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
- Network Equipment Training
- Collaborative Research
- AI-Assisted Software Development
- Centralized Identity Management
- GPU Job Scheduling
- Research Experiment Tracking
- Dataset & Model Versioning
- Physical Infrastructure Documentation
- Equipment Inventory Management
- Independent Backup & Recovery Testing

---

## 2. AI & GPU Servers

### 2.1. AI Server Type A — NVIDIA A100

#### Option A — Factory Assembled Server (Preferred)

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server | HPE ProLiant DL380 Gen11 8SFF CTO | 1 | 5 |
| CPU | Intel Xeon Silver 4410Y, 12 cores | 2 | 10 |
| RAM | 32GB DDR5 ECC RDIMM | 16 | 80 |
| GPU | HPE NVIDIA A100 80GB PCIe Non-CEC | 2 | 10 |
| OS SSD | HPE Enterprise SSD 960GB | 2 | 10 |
| Data SSD | HPE Enterprise NVMe SSD 3.84TB | 2 | 10 |
| RAID Controller | HPE Smart Array, matched to OS drives | 1 | 5 |
| NIC | HPE Dual-Port 10/25GbE SFP28 | 1 | 5 |
| PSU | HPE redundant hot-plug PSU, load-rated | 2 | 10 |
| GPU Power Kit | HPE P39102-B21 | 1 set | 5 sets |
| Fan Kit | HPE P48820-B21 | 1 set | 5 sets |
| PCIe Riser | HPE GPU-compatible riser configuration | 1 set | 5 sets |
| Heatsink | HPE-approved for selected CPU/GPU configuration | 2 | 10 |
| Drive Backplane | HPE-supported OS and NVMe drive configuration | 1 set | 5 sets |
| Drive Carriers | Compatible with selected drives and backplane | As required | As required |
| Rack Rail | HPE DL380 Gen11 | 1 set | 5 sets |
| Cable Management Arm | HPE-compatible | 1 | 5 |
| iLO | HPE iLO 6 Advanced | 1 | 5 |
| Warranty | Manufacturer-supported, 5 years requested | 1 | 5 |

**Order Type:** Fully configured, factory assembled and tested.

**GPU Part Number:** `R9P49C`

**Storage Configuration:**
- OS SSD: 2 × 960GB, RAID 1.
- Local AI Data: 2 × 3.84TB NVMe, mirrored where supported.
- NVMe drives must use a supported backplane and connection path.
- Do not assume the OS RAID controller supports the NVMe drives.

#### Option B — Component-Based Assembly (Alternative)

Only if Option A is unavailable.

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server Chassis | HPE DL380 Gen11 8SFF CTO | 1 | 5 |
| CPU | Intel Xeon Silver 4410Y | 2 | 10 |
| RAM | HPE 32GB DDR5 ECC RDIMM | 16 | 80 |
| GPU | HPE NVIDIA A100 80GB PCIe, R9P49C | 2 | 10 |
| OS SSD | HPE Enterprise 960GB | 2 | 10 |
| Data SSD | HPE Enterprise NVMe 3.84TB | 2 | 10 |
| RAID Controller | HPE Smart Array, matched to OS drives | 1 | 5 |
| NIC | HPE Dual-Port 10/25GbE SFP28 | 1 | 5 |
| GPU Power Kit | HPE P39102-B21 | 1 set | 5 sets |
| Fan Kit | HPE P48820-B21 | 1 set | 5 sets |
| PCIe Riser | HPE GPU-compatible | 1 set | 5 sets |
| Heatsink | HPE-approved | 2 | 10 |
| PSU | HPE hot-plug, load-rated | 2 | 10 |
| Backplane & Cables | HPE-supported OS and NVMe configuration | 1 set | 5 sets |
| Drive Carriers | HPE-compatible | As required | As required |
| Rack Rail | HPE DL380 Gen11 | 1 set | 5 sets |
| Cable Management Arm | HPE-compatible | 1 | 5 |
| iLO License | HPE iLO 6 Advanced | 1 | 5 |
| Warranty | Manufacturer-supported or authorized supplier | 1 | 5 |

The supplier must validate the complete configuration before ordering.

#### Server Capacity

- Physical Servers: 5
- Physical CPU Cores: 120
- System RAM per Server: 512GB
- Total System RAM: 2560GB
- GPUs per Server: 2
- Total GPUs: 10
- GPU Memory per Server: 160GB
- Total GPU Memory: 800GB
- Local AI Data Storage: 38.4TB raw
- Local AI Data Storage: 19.2TB mirrored, before overhead

---

### 2.2. AI Server Type B — NVIDIA H100

#### Option A — Factory Assembled Server (Preferred)

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server | HPE ProLiant DL380 Gen11 8SFF CTO | 1 | 5 |
| CPU | Intel Xeon Silver 4410Y, 12 cores | 2 | 10 |
| RAM | 32GB DDR5 ECC RDIMM | 16 | 80 |
| GPU | HPE NVIDIA H100 80GB PCIe | 2 | 10 |
| OS SSD | HPE Enterprise SSD 960GB | 2 | 10 |
| Data SSD | HPE Enterprise NVMe SSD 3.84TB | 2 | 10 |
| RAID Controller | HPE Smart Array, matched to OS drives | 1 | 5 |
| NIC | HPE Dual-Port 10/25GbE SFP28 | 1 | 5 |
| PSU | HPE redundant hot-plug PSU, load-rated | 2 | 10 |
| GPU Power Kit | HPE P56072-B21 | 1 set | 5 sets |
| Fan Kit | HPE P48820-B21 | 1 set | 5 sets |
| PCIe Riser | HPE GPU-compatible riser configuration | 1 set | 5 sets |
| Heatsink | HPE high-performance, approved configuration | 2 | 10 |
| Drive Backplane | HPE-supported OS and NVMe drive configuration | 1 set | 5 sets |
| Drive Carriers | Compatible with selected drives and backplane | As required | As required |
| Rack Rail | HPE DL380 Gen11 | 1 set | 5 sets |
| Cable Management Arm | HPE-compatible | 1 | 5 |
| iLO | HPE iLO 6 Advanced | 1 | 5 |
| Warranty | Manufacturer-supported, 5 years requested | 1 | 5 |

**Order Type:** Fully configured, factory assembled and tested.

**GPU Part Number:** `R9S41C`

**Storage Configuration:**
- OS SSD: 2 × 960GB, RAID 1.
- Local AI Data: 2 × 3.84TB NVMe, mirrored where supported.
- NVMe drives must use a supported backplane and connection path.

#### Option B — Component-Based Assembly (Alternative)

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server Chassis | HPE DL380 Gen11 8SFF CTO | 1 | 5 |
| CPU | Intel Xeon Silver 4410Y | 2 | 10 |
| RAM | HPE 32GB DDR5 ECC RDIMM | 16 | 80 |
| GPU | HPE NVIDIA H100 80GB PCIe, R9S41C | 2 | 10 |
| OS SSD | HPE Enterprise 960GB | 2 | 10 |
| Data SSD | HPE Enterprise NVMe 3.84TB | 2 | 10 |
| RAID Controller | HPE Smart Array, matched to OS drives | 1 | 5 |
| NIC | HPE Dual-Port 10/25GbE SFP28 | 1 | 5 |
| GPU Power Kit | HPE P56072-B21 | 1 set | 5 sets |
| Fan Kit | HPE P48820-B21 | 1 set | 5 sets |
| PCIe Riser | HPE GPU-compatible | 1 set | 5 sets |
| Heatsink | HPE high-performance, approved configuration | 2 | 10 |
| PSU | HPE hot-plug, load-rated | 2 | 10 |
| Backplane & Cables | HPE-supported OS and NVMe configuration | 1 set | 5 sets |
| Drive Carriers | HPE-compatible | As required | As required |
| Rack Rail | HPE DL380 Gen11 | 1 set | 5 sets |
| Cable Management Arm | HPE-compatible | 1 | 5 |
| iLO License | HPE iLO 6 Advanced | 1 | 5 |
| Warranty | Manufacturer-supported or authorized supplier | 1 | 5 |

#### Server Capacity

- Physical Servers: 5
- Physical CPU Cores: 120
- System RAM per Server: 512GB
- Total System RAM: 2560GB
- GPUs per Server: 2
- Total GPUs: 10
- GPU Memory per Server: 160GB
- Total GPU Memory: 800GB
- Local AI Data Storage: 38.4TB raw
- Local AI Data Storage: 19.2TB mirrored, before overhead

---

### 2.3. GPU Server Summary

| Component | Total |
|---|---:|
| Physical Servers | 10 |
| Physical CPU Cores | 240 |
| System RAM | 5120GB |
| NVIDIA A100 80GB PCIe | 10 |
| NVIDIA H100 80GB PCIe | 10 |
| Total GPUs | 20 |
| Total GPU Memory | 1600GB |
| OS SSD 960GB | 20 |
| Local AI Data NVMe SSD 3.84TB | 20 |
| Local AI Data Storage — Raw | 76.8TB |
| Local AI Data Storage — Mirrored | 38.4TB |
| Redundant PSU | 20 |
| Dual-Port 25GbE NIC | 10 |

**Note:** Total GPU memory is distributed across 20 GPUs. It is not a single shared memory pool.

---

### 2.4. GPU Server Compatibility Requirements

The supplier must validate:

- Exact server chassis configuration.
- CPU and RAM compatibility.
- One DIMM per memory channel where supported.
- GPU support and maximum GPU count.
- GPU physical dimensions and slot requirements.
- PCIe x16 slot availability.
- PCIe riser compatibility.
- GPU power cable compatibility.
- PSU capacity under simultaneous CPU and GPU load.
- Power redundancy under single-PSU failure.
- Fan and cooling requirements.
- Rack rail compatibility.
- NIC installation alongside both GPUs.
- NVMe backplane and connection compatibility.
- Manufacturer-supported configuration.
- Maximum supported inlet air temperature.
- Simultaneous operation of both GPUs under load.
- GPU interconnect options for the exact PCIe cards.
- Warranty coverage for all installed components.

**Purchase hold:** No GPU server may be ordered before written validation of the complete configuration.

**Manufacturer reference:** [HPE DL380 Gen11 QuickSpecs](https://www.hpe.com/int/en/collaterals/collateral.a50004307enw.html)

**Thermal requirement:** The HPE QuickSpecs list two H100 GPUs in the 8SFF air-cooled configuration at a 25°C inlet temperature. The supplier must confirm the limit for the final configuration.

---

### 2.5. GPU Cluster Interconnect

| Equipment | Specification | Quantity |
|---|---|---:|
| GPU Compute Network | Dedicated high-speed Ethernet or InfiniBand fabric | 1 set, optional |
| Compute Network Switch | 100/200Gbps or higher, workload-dependent | 2, optional |
| Compute Network Adapter | Server-supported, matched to fabric | As required |
| Compute Network Cable | Supported DAC, AOC or optical link | As required |
| Cluster Management Server | Dedicated or hosted management VM | 1 service |
| GPU Job Scheduler | Slurm or approved equivalent | 1 service |

**Procurement condition:** The existing 25GbE network is the baseline for management, storage access and general workloads. Purchase a separate compute fabric only after evaluating distributed-training requirements and the supported GPU server configuration.

---

## 3. Virtualization Servers

### 3.1. Option A — Factory Assembled Server (Preferred)

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server | HPE ProLiant DL380 Gen10 8SFF | 1 | 10 |
| CPU | Intel Xeon Gold 6242, 16 cores | 2 | 20 |
| RAM | 32GB DDR4 ECC RDIMM | 12 | 120 |
| OS SSD | HPE Enterprise SSD 960GB | 2 | 20 |
| Data SSD | HPE Enterprise SSD 3.84TB | 4 | 40 |
| RAID Controller | HPE Smart Array P408i-a, drive-compatible | 1 | 10 |
| NIC | HPE 640FLR-SFP28 Dual-Port 10/25GbE | 1 | 10 |
| PSU | HPE redundant hot-plug PSU, load-rated | 2 | 20 |
| Drive Backplane | HPE 8SFF, compatible with selected drives | 1 set | 10 sets |
| Drive Carriers | HPE-compatible | 6 | 60 |
| Rack Rail | HPE DL380 Gen10 | 1 set | 10 sets |
| Cable Management Arm | HPE-compatible | 1 | 10 |
| iLO | HPE iLO 5 Advanced | 1 | 10 |
| Warranty | Manufacturer or approved supplier, 5 years requested | 1 | 10 |

**Order Type:** Fully configured, assembled and tested.

**Storage Configuration:**
- OS SSD: 2 × 960GB, RAID 1.
- Data SSD: 4 × 3.84TB, RAID 10.
- Data capacity per server: 7.68TB before overhead.
- Local data storage is intended for VM workloads, staging and workloads that do not require shared storage.
- Live migration and HA must use a supported storage or replication design.

### 3.2. Option B — Component-Based Assembly

| Component | Specification | Per Server | Total |
|---|---|---:|---:|
| Server Chassis | HPE DL380 Gen10 8SFF | 1 | 10 |
| CPU | Intel Xeon Gold 6242 | 2 | 20 |
| RAM | HPE 32GB DDR4 ECC RDIMM | 12 | 120 |
| OS SSD | HPE Enterprise 960GB | 2 | 20 |
| Data SSD | HPE Enterprise 3.84TB | 4 | 40 |
| RAID Controller | HPE Smart Array P408i-a | 1 | 10 |
| NIC | HPE 640FLR-SFP28 | 1 | 10 |
| PSU | HPE Flex Slot Platinum, load-rated | 2 | 20 |
| Backplane & Cables | HPE-supported | 1 set | 10 sets |
| Drive Carrier | HPE-compatible | 6 | 60 |
| Rack Rail | HPE DL380 Gen10 | 1 set | 10 sets |
| Cable Management Arm | HPE-compatible | 1 | 10 |
| iLO License | HPE iLO 5 Advanced | 1 | 10 |
| Warranty | Manufacturer or approved supplier | 1 | 10 |

### 3.3. Virtualization Capacity

| Resource | Capacity |
|---|---:|
| Physical Servers | 10 |
| Physical CPU Cores | 320 |
| RAM per Server | 384GB |
| Total RAM | 3840GB |
| Raw Data SSD Capacity | 153.6TB |
| Data SSD Capacity with RAID 10 | 76.8TB |
| Raw OS SSD Capacity | 19.2TB |
| OS SSD Capacity with RAID 1 | 9.6TB |

**Memory population:** 6 DIMMs per CPU, subject to HPE population rules.

**HA capacity:** Reserve sufficient CPU, RAM and storage capacity to tolerate the planned number of host failures.

### 3.4. Hypervisor Platforms

- Proxmox VE — proposed primary platform.
- VMware vSphere — optional secondary platform for education and compatibility research.
- Final platform selection must consider licensing, support and hardware certification.

### 3.5. Virtualization Requirements

- High Availability Cluster
- Live Migration
- Centralized Storage
- Virtual Machine Backup
- Virtual Network Management
- Resource Monitoring
- Disaster Recovery
- Role-Based Access Control
- Host Failure Capacity Planning
- Documented Storage & Replication Architecture

---

## 4. Core Network Infrastructure

### 4.1. Core Switches

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Core Switch | Arista DCS-7050SX3-48YC8C or current supported equivalent | 2 |
| Server Port | 48 × 1/10/25GbE SFP28 per switch | Included |
| Uplink Port | 8 × 40/100GbE QSFP28 per switch | Included |
| Redundant PSU | Matching manufacturer PSU | 4 |
| Cooling Fan | Matching airflow direction | Included |
| Rack Mount Kit | Compatible Arista rack kit | 2 sets |
| Software & Features | Required EOS feature entitlement | 2 |
| Manufacturer Support | 5-year support requested | 2 |

**Order Type:** Complete, factory assembled switches.

**Lifecycle note:** Arista announced 31 December 2026 as the planned last-order date for the original `7050SX3-48YC8` series. Arista identifies the `48YC8C` series as a migration option. Confirm the replacement's support horizon before purchase.

Reference: [Arista End-of-Sale Notice](https://www.arista.com/en/support/advisories-notices/end-of-sale/24134-end-of-sale-of-the-arista-dcs-7050sx3-48yc8-and-dcs-7050sx3-48c8-series)

### 4.2. Access Switches

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Access Switch | Cisco Catalyst C9200L-48T-4X-E or current supported equivalent | 2 |
| Access Port | 48 × Gigabit Ethernet per switch | Included |
| Uplink | 4 × 10GbE SFP+ per switch | Included |
| PSU | Manufacturer-approved | As required |
| Redundant PSU | Compatible optional PSU | 2 |
| Rack Mount Kit | Cisco-compatible | 2 sets |
| Software License | Required Cisco entitlement | 2 |
| Support | Manufacturer support, 5 years requested | 2 |

### 4.3. Laboratory Network Devices

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Laboratory Router | Cisco ISR4331/K9 or supported educational equivalent | 6 |
| Laboratory Switch | Cisco WS-C2960X-48TS-L or supported educational equivalent | 6 |
| Console Cable | Compatible with selected equipment | 10 |
| USB Console Adapter | Compatible with selected equipment and OS | 10 |
| Patch Panel | Cat6A 24-Port | 6 |
| Rack Mount Kit | Compatible with selected equipment | 12 sets |
| Power Cable | Manufacturer-compatible | 12 |
| Training Patch Cord | Cat6A, assorted lengths | 100 |
| Network Training Kit | Structured cabling and patching exercises | 3 sets |
| Fiber Training Kit | Educational fiber connectivity kit | 3 sets |

**Lifecycle requirement:** Confirm end-of-sale and end-of-support dates for all proposed Cisco models. Prefer currently supported replacements when educational functionality is equivalent.

### 4.4. Central Connectivity

| Equipment | Model / Specification | Quantity |
|---|---|---:|
| Core Router | MikroTik CCR2116-12G-4S+ or supported equivalent | 2 |
| Management Switch | Cisco C9200L-48T-4X-E or supported equivalent | 2 |
| Primary Internet Connection | Institution-approved ISP or Starlink | 1 |
| Backup Internet Connection | Independent ISP | 1 |
| Network Gateway | Institution-approved enterprise appliance | 2 |
| Gateway Support | Manufacturer-supported | 2 |

**Availability requirement:** Redundant devices must be assessed as a complete system. Two devices alone do not guarantee failover.

### 4.5. Network Cabling & Connectivity

| Equipment | Specification | Quantity |
|---|---|---:|
| DAC Cable | 25GbE SFP28, HPE/Arista endpoint-compatible | 40 installed |
| Spare DAC Cable | 25GbE SFP28, endpoint-compatible | 4 |
| DAC Cable | 100GbE QSFP28, Arista-compatible | 4 initial |
| DAC Cable | 10GbE SFP+, endpoint-compatible | 10 initial |
| Optical Transceiver | 25GBASE-SR SFP28 | 12 initial |
| Optical Transceiver | 10GBASE-SR SFP+ | 12 initial |
| Fiber Patch Cord | OM4 LC-LC Duplex | 20 initial |
| Ethernet Cable | Cat6A, certified | 100 |
| Patch Panel | Cat6A 48-Port | 4 |
| Fiber Patch Panel | Rackmount, LC duplex | 3 |
| Fiber Distribution Unit | Rackmount, matched to fiber design | 3 |
| Fiber Cable Management | Rack-compatible | 3 sets |
| Fiber Pigtail | OM4 LC, where required | As required |
| Fiber Adapter | LC duplex, where required | As required |
| Fiber Splice Tray | Compatible with selected enclosure | As required |
| Horizontal Cable Manager | 1U | 12 |
| Vertical Cable Manager | Compatible with rack | 6 |
| Rack Label | Equipment identification | 1 set |
| Cable Label | Self-laminating identification | 10 rolls |

**Cable quantities are provisional except for the baseline 40 server links.** The final bill of materials must be derived from the approved connection matrix.

DAC and optical transceivers are alternative media for individual links. Each optical link requires compatible transceivers at both endpoints.

### 4.6. Network Requirements

- VLAN Support
- Inter-VLAN Routing
- Link Aggregation
- Redundant Network Connections
- High-Speed Server Connectivity
- Dedicated Management Network
- Network Traffic Monitoring
- Network Segmentation
- Centralized Network Management
- IPv4 / IPv6 Support
- Network Simulation and Training
- Independent Educational Network
- Documented Network Availability Requirements

### 4.7. Network Compatibility Requirements

- Confirm NIC compatibility with server slots.
- Confirm switch and transceiver compatibility.
- Confirm DAC compatibility at both endpoints.
- Confirm supported optical fiber types.
- Confirm SFP+ and SFP28 port compatibility.
- Confirm uplink speeds and available port counts.
- Confirm all required software licenses.
- Confirm redundant power supply compatibility.
- Confirm supported multi-chassis connectivity where required.
- Confirm compatibility of the final HA design.
- Keep training equipment separate from production infrastructure.

### 4.8. Physical Connection Matrix

| Source | Destination | Speed | Media | Links |
|---|---|---|---|---:|
| GPU Servers | Core 01 | 25G | DAC | 10 |
| GPU Servers | Core 02 | 25G | DAC | 10 |
| Virtualization Servers | Core 01 | 25G | DAC | 10 |
| Virtualization Servers | Core 02 | 25G | DAC | 10 |
| Main NAS | Core 01 | 25G | DAC/Fiber | 1 |
| Main NAS | Core 02 | 25G | DAC/Fiber | 1 |
| Backup NAS | Core 01 | 25G | DAC/Fiber | 1 |
| Backup NAS | Core 02 | 25G | DAC/Fiber | 1 |
| Access Switches | Core 01 | 10G | DAC/Fiber | 2 |
| Access Switches | Core 02 | 10G | DAC/Fiber | 2 |
| Core 01 | Core 02 | 100G | DAC/Fiber | 2–4 |

| Core Port Budget | Per Core |
|---|---:|
| 25GbE Server Ports | 20 |
| 25GbE NAS Ports | 2 |
| 10GbE Access Uplinks | 2 |
| Total SFP28 Ports Used | 24 |
| SFP28 Ports Remaining | 24 |

Router, gateway, management and optional compute-fabric links must be added to the final matrix.

---

## 5. Storage Infrastructure

### 5.1. Main & Backup NAS — Factory Assembled (Preferred)

| Equipment | Specification | Quantity |
|---|---|---:|
| Main NAS | Synology RackStation RS3621xs+ | 1 |
| Backup NAS | Synology RackStation RS3621xs+ | 1 |
| Enterprise HDD | Synology HAT5310-20T, compatibility confirmed | 24 |
| Spare HDD | Synology HAT5310-20T | 2 |
| NAS Network Adapter | Synology E25G30-F2 Dual-Port 25GbE | 2 |
| Rack Rail | Synology RKS-02 or approved equivalent | 2 sets |
| Redundant PSU | Integrated manufacturer configuration | Included |
| Backup Software | Synology Hyper Backup or approved equivalent | 1 set |
| Warranty | Manufacturer-supported, 5 years requested | 2 |

**Order Type:** Complete NAS systems with installed, tested and supported drives.

### 5.2. Optional Expansion Units

| Equipment | Specification | Quantity |
|---|---|---:|
| Main NAS Expansion | Synology RX1217 or RX1217RP | 1 optional |
| Backup NAS Expansion | Matching supported expansion unit | 1 optional |
| Enterprise HDD | Synology-approved 20TB HDD | Up to 24 optional |
| Expansion Cable | Original Synology cable | 2 optional |
| Rack Rail | Manufacturer-approved | 2 sets optional |
| Power Cable | Manufacturer-compatible | As required |

Expansion units must be purchased according to actual capacity requirements.

Do not place the only backup copy on an expansion unit attached to the main NAS.

### 5.3. Optional NVMe & Network Expansion

| Equipment | Specification | Quantity |
|---|---|---:|
| NVMe Host Adapter | Synology E10M20-T1 | 2 optional |
| Enterprise NVMe SSD | Synology-approved model and capacity | 4 optional |
| Alternative Network Adapter | Synology E25G30-F2 | 2 |

**Note:** E10M20-T1 and E25G30-F2 are alternative expansion-slot choices for this NAS configuration.

The baseline prioritizes dual-port 25GbE connectivity. If NVMe caching is required, the supplier must propose a supported alternative.

### 5.4. Storage Capacity

| Storage | Raw Capacity | RAID 6 Capacity |
|---|---:|---:|
| Main NAS — 12 × 20TB | 240TB | 200TB |
| Backup NAS — 12 × 20TB | 240TB | 200TB |
| Optional Main Expansion — 12 × 20TB | 240TB | 200TB |
| Optional Backup Expansion — 12 × 20TB | 240TB | 200TB |

| Baseline Capacity | Total |
|---|---:|
| Installed Raw NAS Capacity | 480TB |
| Main NAS RAID 6 Capacity | 200TB |
| Backup NAS RAID 6 Capacity | 200TB |
| Spare HDD | 2 |

Capacities exclude filesystem overhead, snapshots and reserved free space.

**Backup sizing:** Equal usable capacity does not guarantee sufficient backup retention. Final capacity must account for data growth, change rate, retention period and recovery requirements.

### 5.5. Storage Requirements

- Centralized File Storage
- Network Attached Storage
- Virtual Machine Storage
- AI Model Storage
- Research Dataset Storage
- Automated Backup
- Snapshot Management
- Backup Retention Policies
- Disaster Recovery
- Access Control
- Storage Monitoring
- Independent Backup Copy
- Recovery Testing

### 5.6. Storage Compatibility Requirements

- Confirm HDD compatibility with Synology NAS.
- Confirm expansion unit compatibility.
- Confirm supported network adapters.
- Confirm NVMe installation method.
- Confirm RAID configuration and usable capacity.
- Confirm backup software compatibility.
- Confirm storage performance requirements.
- Confirm independent backup and recovery capability.
- Confirm supported filesystem and snapshot features.
- Confirm shared storage protocol compatibility with the selected hypervisor.

Reference: [Synology Compatibility List](https://www.synology.com/en-global/compatibility)

### 5.7. Independent Backup Infrastructure

| Equipment | Specification | Quantity |
|---|---|---:|
| Backup Server | Dedicated server or approved physical appliance | 1 |
| Backup Software | Proxmox Backup Server or platform-compatible equivalent | 1 set |
| Offline Backup Media | Capacity based on retention policy | 1 set |
| Backup Media Storage Cabinet | Lockable | 1 |
| Backup Monitoring | Integrated with monitoring platform | 1 service |
| Disaster Recovery Documentation | Recovery procedures and dependency inventory | 1 set |
| Backup Recovery Testing | Scheduled acceptance and periodic testing | 1 service |

**Backup requirement:** Maintain independent backup copies, including an offline or otherwise isolated copy for critical research data.

---

## 6. Workstations

### 6.1. Workstation Configuration — Factory Assembled (Preferred)

| Equipment | Specification | Quantity |
|---|---|---:|
| Workstation | HP Z2 Tower G9 or current equivalent | 15 |
| CPU | Intel Core i7, exact model approved in final BOM | 15 |
| RAM | 64GB DDR5 | 15 sets |
| SSD | 2TB NVMe | 15 |
| Network Interface | Gigabit Ethernet or better | 15 |
| Monitor | 27-inch QHD IPS, height adjustable | 30 |
| Keyboard | Wired USB | 15 |
| Mouse | Wired USB | 15 |
| Headset | USB, microphone and noise reduction | 15 |
| Webcam | Full HD USB | 15 |
| UPS | Sized for workstation and two monitors | 15 |
| Ethernet Cable | Cat6A | 15 |
| Display Cable | DisplayPort or HDMI, compatible with workstation | 30 |
| Monitor Arm | Dual-monitor, VESA-compatible | 15 |
| Operating System | Windows 11 Pro, licensed | 15 |
| Warranty | Manufacturer-supported, 5 years requested | 15 |

### 6.2. Alternative — Component-Based Assembly

| Component | Specification | Quantity |
|---|---|---:|
| CPU | Intel Core i7, exact model specified | 15 |
| Motherboard | Compatible with selected CPU and DDR5 | 15 |
| RAM | 64GB DDR5 | 15 sets |
| SSD | 2TB NVMe | 15 |
| Case | Compatible with motherboard and PSU | 15 |
| PSU | Approved for complete configuration | 15 |
| CPU Cooler | Compatible with selected CPU | 15 |
| Network Adapter | Gigabit Ethernet or better | 15 |
| Display Adapter | Integrated or discrete, supporting two QHD displays | 15 |
| Operating System | Windows 11 Pro | 15 |

All peripherals in Section 6.1 must also be included with the alternative configuration.

### 6.3. Software Requirements

- Ubuntu Linux
- Windows 11 Pro
- Visual Studio Code
- JetBrains Development Tools
- Git
- Docker
- Python
- CUDA Development Tools, where required
- Network Simulation Software
- Virtualization Software
- AI Development Tools

### 6.4. Workstation Requirements

- Software Development
- AI Model Development
- Remote GPU Computing
- Network Simulation
- Virtual Machine Access
- Research and Documentation
- Collaborative Programming
- Dual-Monitor Support
- Windows and Linux Compatibility

---

## 7. Rack Infrastructure

### 7.1. Rack Equipment

| Equipment | Specification | Quantity |
|---|---|---:|
| Server Rack | APC NetShelter SX 42U, 1200mm depth or approved equivalent | 3 |
| Network Training Rack | 24U, compatible with selected equipment | 3 |
| Rack PDU | Metered, A/B distribution, load-rated | 6 initial |
| Rack Shelf | Heavy Duty, 2U | 6 |
| Rack Fan | Manufacturer-approved, if required | As required |
| Grounding Kit | Rack grounding and bonding | 3 sets |
| Blanking Panel | 1U / 2U | 30 initial |
| Temperature Sensor | Rack inlet and outlet monitoring | 6 |
| Humidity Sensor | Environmental monitoring | 3 |
| Smoke Detector | Server room compatible | As designed |
| Rack Console | Rackmount LCD KVM console | 1 |
| KVM over IP | Compatible with selected servers | 1 system |
| Rack Cable Manager | Horizontal 1U | 12 |
| Vertical Cable Manager | Compatible with selected rack | 6 |
| Rack Cage Nut | Compatible mounting system | 500 |
| Rack Mounting Screw | Compatible with selected rack | 500 |
| Rack Wheels & Leveling Feet | Manufacturer-compatible | 3 sets |
| Rack Door Sensor | Compatible with environmental monitoring | 3 |
| Rack Water Leak Sensor | Compatible with monitoring system | 3 |
| Rack Brush Panel | Cable entry and airflow management | 6 |

### 7.2. Rack Requirements

- Standard 19-inch mounting system.
- Compatible server and network equipment rails.
- Front and rear access.
- Adequate ventilation.
- Appropriate static and dynamic load capacity.
- Grounding and bonding.
- Redundant power distribution.
- Horizontal and vertical cable management.
- Equipment identification and labeling.
- Lockable doors.
- Environmental monitoring.
- Sufficient space for maintenance and expansion.

### 7.3. Rack Installation Planning

| Rack | Proposed Equipment |
|---|---|
| Server Rack 01 | GPU Servers, distributed according to thermal and power load |
| Server Rack 02 | Virtualization Servers |
| Server Rack 03 | Core Network, NAS, Management and Backup Infrastructure |
| Training Rack 01 | 2 Routers, 2 Switches, patch panels |
| Training Rack 02 | 2 Routers, 2 Switches, patch panels |
| Training Rack 03 | 2 Routers, 2 Switches, patch panels |

The supplier must provide:

- Complete rack layout.
- Rack unit allocation.
- Equipment weight calculation.
- Rack load calculation.
- Power distribution plan.
- Cable routing plan.
- Cooling and airflow plan.
- Grounding plan.
- Maintenance clearance plan.
- Expansion capacity.

**Note:** The final GPU server distribution must be determined by the electrical and thermal design. Add racks if the three-rack arrangement cannot meet the design requirements.

---

## 8. Power & Cooling

### 8.1. Power Infrastructure

| Equipment | Specification | Quantity |
|---|---|---:|
| Enterprise UPS | APC Smart-UPS SRT or equivalent, online double conversion | As engineered |
| Battery Module | Manufacturer-compatible, runtime-rated | As engineered |
| Electrical Panel | Dedicated Server Room | 1 |
| Grounding System | Protective Earth | 1 |
| Environmental Monitor | Temperature / Humidity | 1 system |
| Rack PDU | Metered, compatible with UPS and load | 6 initial |
| UPS Network Management Card | Compatible with selected UPS | 1 per UPS |
| Server Power Cable | IEC C13/C14 or C19/C20, as required | 80 initial |
| Spare Power Cable | Compatible with selected equipment | 20 |
| Surge Protection Device | Approved for electrical panel | 1 set |
| Emergency Power Management | Approved facility solution | 1 set |
| Power Monitoring | Metered branch and rack monitoring | 1 system |
| Emergency Generator Integration | University facility compatibility | 1 assessment |

### 8.2. Cooling & Fire Protection

| Equipment | Specification | Quantity |
|---|---|---:|
| Cooling System | Dedicated server room cooling | As engineered |
| Cooling Redundancy | N+1 design target | 1 system |
| Fire Suppression | Data-center-compatible, facilities-approved | 1 system |
| Water Leak Sensor | Server room compatible | 2 initial |
| Environmental Alarm | Integrated temperature and humidity alerts | 1 system |
| Airflow Management | Rack-compatible accessories | 1 set |
| Fire Detection | Facilities-approved early detection system | 1 system |

### 8.3. Power Requirements

- Dual redundant PSU for all servers.
- Independent A/B power distribution.
- Dedicated electrical circuits.
- Dedicated server room electrical panel.
- UPS capacity based on full configured load.
- Battery runtime calculation.
- Electrical grounding.
- Overcurrent protection.
- Surge protection.
- Emergency power management.
- Power consumption monitoring.
- Defined behavior during utility power failure.
- Documented shutdown and recovery procedures.

### 8.4. Cooling Requirements

- Dedicated server room cooling.
- Thermal load calculation.
- Continuous cooling operation.
- Appropriate airflow management.
- Temperature monitoring.
- Humidity monitoring.
- Cooling redundancy assessment.
- Environmental alarm system.
- GPU server inlet temperature compliance.
- Maintenance access without interrupting critical cooling.

### 8.5. Electrical & Thermal Assessment

UPS capacity, battery runtime, PDU ratings and cooling capacity must be calculated from the final equipment configuration.

The supplier must provide:

- Total maximum power consumption.
- Estimated average power consumption.
- Required UPS capacity.
- Required battery capacity.
- Estimated UPS runtime.
- Required cooling capacity.
- Electrical circuit requirements.
- Grounding requirements.
- Single-PSU failure load.
- A/B distribution failure assessment.
- Future expansion allowance.

**Purchase hold:** Final UPS, PDU and cooling models must not be ordered before electrical and thermal assessment.

All electrical installation work must be approved by qualified facilities personnel.

---

## 9. Laboratory Tools & Installation Equipment

### 9.1. Network Installation Tools

| Equipment | Specification | Quantity |
|---|---|---:|
| Network Cable Tester | Cat6 / Cat6A compatible | 3 |
| Network Cable Certification Tester | Cat6A certification, or contractor service | 1 |
| Cable Crimping Tool | RJ45 compatible | 3 |
| RJ45 Connector | Cat6A compatible | 200 |
| Cat6A Keystone Jack | Compatible with selected patch panels | 200 |
| Fiber Cleaning Kit | LC / SC connector compatible | 2 |
| Label Printer | Network cable and equipment labeling | 1 |
| Label Tape | Compatible with label printer | 10 |
| Digital Multimeter | Professional, appropriately rated | 2 |
| Equipment Trolley | Heavy-duty equipment transport | 1 |
| Fiber Optic Inspection Tool | Professional connector inspection | 1 |
| Fiber Patch Cable Tester | Compatible with installed fiber types | 1 |
| Optical Power Meter | Compatible with installed fiber types | 1 |
| Fiber Certification Service | Installation acceptance | 1 service |

### 9.2. Rack Installation & Maintenance Tools

| Equipment | Specification | Quantity |
|---|---|---:|
| Professional Tool Kit | Complete network installation toolkit | 3 |
| Precision Screwdriver Set | Interchangeable bits | 3 |
| Ratchet Wrench Set | Multiple socket sizes | 3 |
| Hex Key Set | Metric sizes | 3 |
| Torque Screwdriver | Adjustable torque | 2 |
| Combination Pliers | Insulated handle | 3 |
| Side Cutting Pliers | Cable and cable tie cutting | 3 |
| Wire Stripping Tool | Adjustable wire stripper | 3 |
| Cable Jacket Stripper | Cat6 / Cat6A compatible | 3 |
| Punch Down Tool | 110 / Krone compatible | 3 |
| Rack Mounting Screw Set | Compatible with selected racks | 5 sets |
| Cage Nut Set | Compatible with selected racks | 500 |
| Rack Screw Set | Compatible with selected racks | 500 |
| Cage Nut Installation Tool | Rack installation | 3 |
| Rack Mounting Bracket | Compatible with selected equipment | 10 sets |
| Velcro Cable Tie | Reusable, assorted sizes | 500 |
| Cable Tie | Assorted sizes | 500 |
| Cable Management Sleeve | Protective cable organization | 10 sets |
| Cable Identification Labels | Self-laminating | 10 rolls |
| Permanent Label Marker | Equipment identification | 10 |
| Rack Server Lift | Rated for server installation | 1 |

### 9.3. Electronic Equipment Maintenance

| Equipment | Specification | Quantity |
|---|---|---:|
| ESD Wrist Strap | Antistatic protection | 6 |
| ESD Mat | Antistatic maintenance mat | 3 |
| ESD Gloves | Electronic equipment handling | 6 pairs |
| Flashlight | Portable inspection light | 3 |
| Portable Tool Case | Lockable | 3 |
| Compressed Air Duster | Electronics-compatible | 3 |
| Equipment Cleaning Kit | Electronic equipment cleaning | 3 |
| ESD Storage Bag | Electronic component storage | 100 |

### 9.4. Installation Requirements

- All tools must be suitable for professional use.
- Rack screws and cage nuts must match the selected racks.
- Mounting brackets must match installed equipment.
- Cable management accessories must support the final cable layout.
- ESD protection must be provided for electronic maintenance.
- All installation accessories must be included in the quotation.
- Specialized fiber installation and electrical work must be performed by qualified personnel.

---

## 10. Software & Services

### 10.1. Operating Systems

| Software | Purpose |
|---|---|
| Ubuntu Server LTS | Server Operating System |
| Debian | Linux Laboratory |
| Windows 11 Pro | Workstation Operating System |

### 10.2. Virtualization & Containerization

| Software | Purpose |
|---|---|
| Proxmox VE | Primary Virtualization Platform |
| VMware vSphere | Optional Education & Compatibility Platform |
| Proxmox Backup Server | Virtual Machine Backup |
| Docker | Containerization |
| Kubernetes | Container Orchestration |

### 10.3. Artificial Intelligence & Deep Learning

| Software | Purpose |
|---|---|
| JupyterLab | AI Research |
| JupyterHub | Multi-User Research Environments |
| PyTorch | Deep Learning |
| CUDA Toolkit | GPU Computing |
| NVIDIA Container Toolkit | GPU Containers |
| vLLM | Local LLM Serving |
| Ollama | Local LLM |
| Open WebUI | Internal AI Interface |
| MLflow | Experiment Tracking & Model Registry |
| DVC | Dataset & Model Versioning |
| Slurm | GPU Job Scheduling |

### 10.4. Development & Collaboration

| Software | Purpose |
|---|---|
| GitLab | Source Code Management |
| GitLab Runner | CI/CD |
| Mattermost | Internal Collaboration |
| Wiki.js | Knowledge Management, optional |
| BookStack | Research Documentation |
| Nextcloud | File Sharing |
| Moodle | Educational Platform |
| Harbor | Container Registry |
| Nexus Repository | Package & Artifact Repository |
| OpenProject | Research & Project Management |
| Zotero | Research Reference Management |

### 10.5. Database & Storage

| Software | Purpose |
|---|---|
| PostgreSQL | Database |
| Redis | Caching |
| MinIO | Object Storage |

### 10.6. Network Simulation & Automation

| Software | Purpose |
|---|---|
| GNS3 | Network Simulation |
| EVE-NG | Network Simulation |
| Ansible | Infrastructure Automation |
| Nginx | Web Server |
| NetBox | Network & Infrastructure Documentation |

### 10.7. Monitoring & Management

| Software | Purpose |
|---|---|
| Grafana | Monitoring Dashboards |
| Prometheus | Metrics Collection |
| Zabbix | Infrastructure Monitoring |
| Snipe-IT | Equipment Inventory |
| Keycloak | Centralized Identity Management |
| Apache Guacamole | Remote Desktop Access |

### 10.8. Software Licensing Requirements

- Confirm institutional licensing options.
- Confirm software compatibility.
- Include commercial licenses where required.
- Include support and maintenance costs.
- Document software versions.
- Document license ownership.
- Include renewal costs in the annual budget.
- Confirm lawful access to network simulation images.
- Confirm licensing for GPU software and commercial AI tools.
- Avoid duplicate platforms unless required for education or research.

### 10.9. Software Deployment Priorities

| Category | Primary | Alternative / Research |
|---|---|---|
| Virtualization | Proxmox VE | VMware vSphere |
| Knowledge Management | BookStack | Wiki.js |
| Network Simulation | GNS3 | EVE-NG |
| Monitoring | Zabbix + Grafana | Prometheus for application metrics |
| LLM Serving | vLLM | Ollama |
| GPU Scheduling | Slurm | Platform-specific alternatives |
| Container Registry | Harbor | GitLab Container Registry |
| Artifact Repository | Nexus | GitLab Package Registry |

---

## 11. Hardware Compatibility Matrix

| Component | Required Compatibility |
|---|---|
| NVIDIA A100 80GB PCIe | DL380 Gen11, approved GPU configuration |
| NVIDIA H100 80GB PCIe | DL380 Gen11, approved GPU configuration |
| Intel Xeon Silver 4410Y | DL380 Gen11 |
| Intel Xeon Gold 6242 | DL380 Gen10 |
| DDR5 ECC RDIMM | Gen11 memory configuration |
| DDR4 ECC RDIMM | Gen10 memory configuration |
| 25GbE SFP28 NIC | Server slot and core switch |
| 25GbE DAC | NIC and core switch |
| 100GbE DAC | Compatible QSFP28 endpoints |
| 10GbE SFP+ | Compatible 10GbE endpoints |
| OM4 LC-LC | Compatible SR transceivers |
| Enterprise SSD | Compatible RAID controller and backplane |
| Enterprise NVMe SSD | Supported PCIe connection and backplane |
| Enterprise HDD | NAS / expansion unit compatibility list |
| RX1217 / RX1217RP | Compatible Synology NAS |
| E25G30-F2 | RS3621xs+ and supported DSM version |
| E10M20-T1 | NAS expansion slot and supported SSD |
| GPU Power Kit | Specific GPU and server |
| Rack Rail | Specific server generation |
| PSU | Server configuration and PDU |
| Rack Mounting Kit | Selected rack and equipment |
| UPS | Total electrical load |
| PDU | UPS and connected equipment |
| Workstation RAM | Selected workstation platform |
| Workstation UPS | Workstation and monitor load |
| Starlink Adapter | Selected Starlink kit and router |
| Optical Transceiver | Both link endpoints and fiber type |
| KVM | Selected server video and USB interfaces |

**Validation status:** All items remain subject to exact part-number and complete-system validation.

---

## 12. Final Hardware Summary

### 12.1. Computing Infrastructure

| Equipment | Quantity |
|---|---:|
| HPE DL380 Gen11 — A100 Configuration | 5 |
| HPE DL380 Gen11 — H100 Configuration | 5 |
| HPE DL380 Gen10 | 10 |
| NVIDIA A100 80GB PCIe | 10 |
| NVIDIA H100 80GB PCIe | 10 |
| Workstation | 15 |
| Workstation UPS | 15 |
| QHD Monitor | 30 |
| Keyboard | 15 |
| Mouse | 15 |
| Headset | 15 |
| Webcam | 15 |

### 12.2. Total Computing Capacity

| Resource | Total |
|---|---:|
| Physical Servers | 20 |
| Physical CPU Cores | 560 |
| CPU Threads | 1120, with Hyper-Threading enabled |
| Total Server RAM | 8960GB |
| Total GPUs | 20 |
| Total GPU Memory | 1600GB |
| Raw Virtualization Data SSD Capacity | 153.6TB |
| Virtualization Data SSD Capacity, RAID 10 | 76.8TB |
| Raw Virtualization OS SSD Capacity | 19.2TB |
| Raw GPU Server OS SSD Capacity | 19.2TB |
| Raw GPU Server Local AI Data SSD Capacity | 76.8TB |
| GPU Server Local AI Data Capacity, Mirrored | 38.4TB |

### 12.3. Network Infrastructure

| Equipment | Quantity |
|---|---:|
| Core Switch | 2 |
| Access Switch | 2 |
| Lab Switch | 6 |
| Lab Router | 6 |
| Core Router | 2 |
| Management Switch | 2 |
| Network Gateway | 2 |
| 25GbE DAC | 40 installed + 4 spare |
| 100GbE DAC | 4 initial + 2 spare |
| 10GbE DAC | 10 initial |
| Fiber Patch Panel | 3 |
| GPU Compute Fabric | Optional |

### 12.4. Storage Infrastructure

| Equipment | Quantity |
|---|---:|
| Main NAS | 1 |
| Backup NAS | 1 |
| NAS Expansion Unit | Up to 2 optional |
| Enterprise HDD 20TB | 24 installed |
| Spare HDD 20TB | 2 |
| Dual-Port 25GbE NAS Adapter | 2 |
| Independent Backup Server | 1 |
| Offline Backup Media | 1 set |
| Raw NAS Capacity | 480TB baseline |

### 12.5. Rack & Power Infrastructure

| Equipment | Quantity |
|---|---:|
| Server Rack 42U | 3 initial |
| Training Rack 24U | 3 |
| Enterprise UPS | As engineered |
| Rack PDU | 6 initial |
| Cooling System | N+1 design, as engineered |
| Rack Shelf | 6 |
| Rack Console | 1 |
| KVM over IP | 1 system |

---

## 13. Spare Parts

### 13.1. Server Spare Parts

| Equipment | Specification | Quantity |
|---|---|---:|
| Enterprise OS SSD | Compatible with selected servers | 4 |
| Enterprise Data SSD | Compatible with Gen10 virtualization servers | 4 |
| Enterprise NVMe SSD | Compatible with Gen11 GPU servers | 4 |
| ECC DDR4 RAM | Compatible with Gen10 | 4 |
| ECC DDR5 RAM | Compatible with Gen11 | 4 |
| Server PSU | Compatible with selected server models | 4 |
| Server Fan | Compatible with selected server models | 6 |
| GPU Power Cable | Compatible with selected GPU servers | 2 sets |
| GPU Riser | Compatible with selected GPU servers | 2 sets |
| Drive Carrier | Compatible with selected servers | 10 |
| Rack Rail | Compatible with selected servers | 2 sets |

### 13.2. Network Spare Parts

| Equipment | Specification | Quantity |
|---|---|---:|
| 25GbE Network Adapter | Dual-Port SFP28, server-compatible | 2 |
| SFP28 Transceiver | 25GBASE-SR | 4 |
| SFP+ Transceiver | 10GBASE-SR | 4 |
| DAC Cable | 25GbE SFP28 | 4 |
| DAC Cable | 100GbE QSFP28 | 2 |
| Ethernet Cable | Cat6A | 20 |
| Power Cable | Compatible with selected equipment | 20 |
| USB Console Adapter | Compatible with selected equipment | 5 |

### 13.3. Spare Parts Requirements

- Spare parts must be compatible with installed equipment.
- Spare parts must be included separately in the BOM.
- Spare parts must be labeled and documented.
- Warranty and storage conditions must be specified.
- Spare parts must not be counted as installed equipment.
- Common spare parts must be mapped to supported equipment models.
- Duplicate spare quantities across sections must not be counted twice.

---

## 14. Official Hardware References

### 14.1. Server References

- [HPE DL380 Gen11 QuickSpecs](https://www.hpe.com/int/en/collaterals/collateral.a50004307enw.html)
- [HPE DL380 Gen10 QuickSpecs](https://www.hpe.com/psnow/doc/a00008180enw)
- [HPE QuickSpecs](https://www.hpe.com/info/qs)
- [NVIDIA Accelerators for HPE](https://www.hpe.com/psnow/downloadDoc/NVIDIA%20Accelerators%20for%20HPE-c04123180.pdf)

### 14.2. GPU References

- [NVIDIA A100](https://www.nvidia.com/en-us/data-center/a100/)
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)

### 14.3. Storage References

- [Synology Compatibility List](https://www.synology.com/en-global/compatibility)
- [Synology RS3621xs+](https://www.synology.com/en-global/products/RS3621xs+)
- [Synology RX1217](https://www.synology.com/en-global/products/RX1217)
- [Synology E25G30-F2](https://www.synology.com/en-us/products/E25G30-F2)

### 14.4. Network References

- [Arista Networks](https://www.arista.com/)
- [Arista 7050SX3 End-of-Sale Notice](https://www.arista.com/en/support/advisories-notices/end-of-sale/24134-end-of-sale-of-the-arista-dcs-7050sx3-48yc8-and-dcs-7050sx3-48c8-series)
- [MikroTik CCR2116-12G-4S+](https://mikrotik.com/product/ccr2116_12g_4splus)
- [Cisco Product Documentation](https://www.cisco.com/)

---

## 15. Procurement Acceptance Criteria

### 15.1. Technical Documentation

The supplier must provide:

- Complete Bill of Materials (BOM).
- Exact manufacturer part numbers.
- Exact equipment quantities.
- Manufacturer datasheets.
- Server configuration validation.
- Network topology diagram.
- Physical connection matrix.
- Rack layout.
- Installation documentation.
- Warranty and support documentation.
- Product lifecycle and end-of-support dates.

### 15.2. Compatibility Validation

The supplier must provide:

- GPU and PCIe riser compatibility confirmation.
- GPU power cable compatibility confirmation.
- CPU and RAM compatibility confirmation.
- NIC and switch compatibility confirmation.
- DAC and transceiver compatibility confirmation.
- NAS and HDD compatibility confirmation.
- RAID controller and SSD compatibility confirmation.
- NVMe backplane compatibility confirmation.
- Rack rail compatibility confirmation.
- PSU and PDU compatibility confirmation.
- Software and hardware compatibility confirmation.

### 15.3. Infrastructure Assessment

The supplier must provide:

- Power consumption calculation.
- UPS capacity calculation.
- Battery runtime calculation.
- Cooling capacity calculation.
- Rack load calculation.
- Grounding requirements.
- Cable management plan.
- Installation plan.
- Redundancy and failure-impact assessment.
- Capacity expansion plan.

### 15.4. Delivery & Acceptance

- Factory integration.
- Complete equipment delivery.
- Installation and configuration.
- Hardware acceptance testing.
- Network connectivity testing.
- Storage performance testing.
- GPU computing validation.
- Virtualization validation.
- Backup and recovery validation.
- Redundant power validation.
- Environmental monitoring validation.
- Final operational documentation.
- Warranty activation.

### 15.5. Acceptance Test Plan

| Test | Acceptance Requirement |
|---|---|
| GPU Server | Both GPUs recognized and operational under approved workload |
| GPU Memory | Full specified memory recognized on each GPU |
| CPU & RAM | Full capacity recognized and stable |
| Server Storage | RAID and local data volumes match specification |
| Network | All links operate at agreed speed |
| Redundant Connectivity | Approved failover requirements demonstrated |
| NAS | Usable capacity and performance meet agreed targets |
| Virtualization | Cluster, migration and HA requirements demonstrated |
| Backup | Successful restoration of representative VM and research data |
| Power | Approved A/B power redundancy demonstrated |
| Cooling | Inlet temperature remains within manufacturer limits |
| Documentation | Final as-built BOM and diagrams delivered |

Testing must follow manufacturer-approved procedures and the university's acceptance plan.

**Order status: Pending supplier validation.**

---

## 16. Presentation & Collaboration Equipment

### 16.1. Presentation Equipment

| Equipment | Quantity | Model / Specification |
|---|---:|---|
| Video Projector | 1 | Epson EB-L260F, Full HD laser or equivalent |
| Motorized Projection Screen | 1 | 120–150 inches, 16:9 |
| Large Presentation Display | 1 | Samsung QMC 85-inch 4K UHD or equivalent |
| Group Display | 3 | 55-inch 4K UHD |
| Wireless Presentation System | 3 | Windows, Linux and macOS compatible |
| Conference Camera | 1 | 4K USB |
| Conference Speakerphone | 1 | USB, echo cancellation |
| Whiteboard | 3 | Magnetic, one per group |
| Main Whiteboard | 1 | Large magnetic whiteboard |

**Optional projector upgrade:** 4K UHD laser projector, subject to room dimensions and budget.

### 16.2. Presentation Accessories

| Equipment | Quantity | Specification |
|---|---:|---|
| HDMI / USB-C Adapter Kit | 3 | HDMI, DisplayPort and USB-C video output |
| Presentation Remote | 2 | USB receiver, slide control |
| Display Mounting Kit | 4 | Rated for display weight and VESA pattern |
| Projector Ceiling Mount | 1 | Compatible with selected projector |
| HDMI Cable | 5 | 4K UHD, suitable length |
| HDMI Extender | 2 | Long-distance video transmission |
| Projection Screen Mounting Kit | 1 | Compatible with selected screen |
| Soundbar | 1 | Compatible with presentation display |
| Presentation UPS | 1 | Sized for selected presentation equipment |

### 16.3. Presentation Requirements

- Support for 4K video output.
- Compatibility with Linux and Windows.
- Wireless screen sharing.
- Group presentation capability.
- Video conferencing.
- Centralized presentation system.
- Suitable projector brightness.
- Compatible mounting accessories.

---

## 17. Printing & Document Management

### 17.1. Printing Equipment

| Equipment | Quantity | Model / Specification |
|---|---:|---|
| Color Multifunction Printer | 1 | HP Color LaserJet Pro MFP 4303fdw, A4 |
| Monochrome Laser Printer | 1 | HP LaserJet Pro MFP 4103fdw |
| Document Scanner | 1 | Duplex scanning, automatic document feeder |

### 17.2. Consumables

| Equipment | Quantity | Specification |
|---|---:|---|
| Printer Paper | 20 packs | A4, 80 gsm |
| A3 Paper | 5 packs | A3, 80 gsm |
| Spare Toner & Consumables | 2 sets per printer | Compatible with selected printers |
| Stationery Kit | 15 | Notebooks, pens, folders and writing supplies |
| Whiteboard Supplies | 1 sets | Markers, erasers and cleaning supplies |
| Laminating Pouches | 2 packs | A3/A4 |
| Binding Covers | 100 | Compatible with selected machine |

### 17.3. Document Management Requirements

- Network printing.
- Centralized printer management.
- Linux and Windows compatibility.
- Duplex printing and scanning.
- Digital document archiving.
- Secure document disposal.
- Availability of replacement consumables.

---

## 18. Equipment Storage & Organization

### 18.1. Equipment Storage

| Equipment | Quantity | Specification |
|---|---:|---|
| Equipment Storage Cabinet | 3 | Lockable, adjustable shelves |
| Spare Parts Cabinet | 2 | Lockable, organized storage compartments |
| Tool Storage Cabinet | 2 | Lockable, suitable for installation tools |
| Component Storage Box | 20 | Labeled compartments |
| ESD Storage Bag | 100 | Antistatic electronic component storage |
| Equipment Identification Label | 200 | Durable, removable labels |
| Equipment Inventory Barcode | 200 | Inventory identification |
| Secure Document Cabinet | 2 | Lockable research documentation storage |
| Personal Locker | 15 | Lockable |
| Visitor Registration Station | 1 | Institutional access records |

### 18.2. Storage Requirements

- Organized storage for spare parts.
- Dedicated storage for network tools.
- Secure storage for electronic components.
- Antistatic protection.
- Equipment inventory management.
- Component identification.
- Controlled access to valuable equipment.

### 18.3. Physical Access Equipment

| Equipment | Quantity | Specification |
|---|---:|---|
| Access Control Reader | 2 | University-approved access system |
| Electronic Door Lock | 2 | Facilities-approved |
| CCTV Camera | As required | Institution-approved coverage |
| CCTV Recorder | 1 | Compatible with selected cameras |
| Lockable Server Rack | 3 | Integrated with selected racks |
| Visitor Registration System | 1 | Institution-approved |

**Requirements:** Physical access and camera installation must comply with university policy, privacy requirements and emergency exit regulations.

---

## 19. Kitchenette & Welfare Equipment

| Equipment | Quantity | Specification |
|---|---:|---|
| Automatic Coffee Machine | 1 | Bean-to-cup, automatic cleaning |
| Tea Maker | 1 | Automatic shutoff |
| Electric Kettle | 2 | Automatic shutoff |
| Refrigerator | 1 | 200–300 L, shared use |
| Microwave Oven | 1 | 25–30 L |
| Water Dispenser | 1 | Hot and cold water |
| Water Filter System | 1 | Compatible with local water supply |
| Coffee Grinder | 1 optional | If not integrated |
---

## 20. Comfort, Lighting & Environment

### 20.1. Environmental Equipment

| Equipment | Quantity | Specification |
|---|---:|---|
| Meeting Table | 1 | Shared research meetings |
| Meeting Chair | 8 | Meeting area |
| Collaboration Table | 3 | One per student group |
| Coat Rack | 2 | Shared laboratory |
| Air Conditioning System | As required | Sized by HVAC engineer |
| Air Purifier | 2 | HEPA filtration |

### 20.2. Safety & Cleaning Equipment

| Equipment | Quantity | Specification |
|---|---:|---|
| First Aid Kit | 2 | Accessible locations |
| Fire Extinguisher | As required | Approved type and placement |
| Cleaning Equipment | 1 set | cleaning supplies |

### 20.3. Environmental Requirements

- Suitable lighting for computer work.
- Reduced screen glare.
- Adequate ventilation.
- Temperature and humidity monitoring.
- Noise reduction.
- Emergency exit accessibility.
- Fire safety compliance.
- Electrical safety compliance.

---

## 21. Starlink Internet Connectivity

### 21.1. Starlink Hardware

| Equipment | Quantity | Specification |
|---|---:|---|
| Complete Starlink Kit | 1 | Complete manufacturer-supported kit |
| Ethernet Adapter | 1 | Only if not integrated into selected model |
| Outdoor Mounting Kit | 1 | Compatible with selected dish |
| Weatherproof Cable Entry Kit | 1 | Outdoor-to-indoor cable routing |

### 21.2. Complete Starlink Kit Contents

The complete kit must include:

- Satellite dish.
- Compatible Starlink router.
- Power supply.
- Power cable.
- Dish-to-router cable.
- Mounting hardware.
- Required manufacturer accessories.

### 21.3. Installation Requirements

- Confirm service availability.
- Confirm legal authorization at the university site.
- Include all required installation accessories.
- Verify Ethernet connectivity to the core router.
- Include installation and activation.
- Confirm compatibility of all components.
- Document subscription ownership.
- Obtain facilities approval for outdoor installation.

### 21.4. Internet Connectivity Requirements

- Primary internet connectivity.
- Independent backup internet connection.
- Automatic failover capability.
- Centralized internet management.
- Bandwidth monitoring.
- Connection availability monitoring.
- Institutional network integration.

---

## 22. AI Subscriptions & Internet Services

### 22.1. AI Development Subscriptions

| Service | Quantity | Minimum Requirements |
|---|---:|---|
| Claude Code Subscription | 15 | Official Anthropic plan supporting Claude Code |
| ChatGPT Subscription | 15 | Paid plan suitable for research and programming |
| Claude API Credits | 1 budget | Separate usage-based API budget, if required |
| OpenAI API Credits | 1 budget | Separate usage-based API budget, if required |

### 22.2. AI Subscription Requirements

- Claude Code access for software development.
- ChatGPT access for research and programming.
- Individual user accounts or approved organizational plans.
- Institutional account management where available.
- Official provider subscriptions.
- Documented subscription ownership.
- Annual subscription budget.
- Renewal and billing management.
- Separate API usage budget where required.

### 22.3. VPN & Internet Services

| Service | Quantity | Minimum Requirements |
|---|---:|---|
| VPN Subscription | 1 | Institution-approved service |
| Static Public IP | 1, if required | Provider-supported institutional connectivity |
| Starlink Subscription | 1 | Compatible with selected Starlink kit |
| Backup ISP Subscription | 1 | Independent internet connection |

### 22.4. VPN Requirements

- Institutional use authorization.
- Provider-supported connection methods.
- Compatibility with laboratory network infrastructure.
- Documented subscription ownership.
- Annual renewal budget.
- Compliance with university policies and applicable regulations.

### 22.5. Licensing & Data Governance

- Prefer official subscriptions purchased directly from providers.
- Avoid unofficially resold accounts.
- Use individual accounts or approved organizational plans.
- Confirm institutional eligibility.
- Confirm service availability and regional restrictions.
- Confirm applicable licensing terms.
- Confirm whether API usage is billed separately.
- Include annual subscription and renewal costs.
- Document account ownership and billing.
- Document renewal dates.
- Obtain institutional approval before submitting confidential university data to external AI services.

---

## 23. Additional Procurement & Compatibility Requirements

### 23.1. Presentation & Workstation Compatibility

- Confirm projector and display compatibility.
- Verify HDMI, DisplayPort and USB-C connectivity.
- Confirm VESA mounting patterns.
- Confirm mounting weight limits.
- Verify wireless presentation compatibility.
- Confirm conference equipment compatibility.
- Confirm dual-monitor support for every workstation.

### 23.2. Printing & Document Management

- Verify printer support on Linux and Windows.
- Verify scanner support on Linux and Windows.
- Confirm network printing capabilities.
- Confirm consumable availability.
- Include spare toner and supplies.

### 23.3. Electrical & Installation Requirements

- Verify electrical voltage.
- Verify plug type.
- Verify grounding.
- Verify electrical circuit capacity.
- Include mounting brackets.
- Include cables and adapters.
- Include installation labor.
- Confirm ventilation requirements.
- Confirm cooling requirements.
- Include rack installation accessories.

### 23.4. Warranty & Support

- Confirm manufacturer warranty.
- Confirm local service availability.
- Confirm maintenance arrangements.
- Confirm replacement part availability.
- Confirm support response times.
- Include support entitlement where required.
- Document equipment serial numbers.
- Document warranty expiration dates.
- Confirm product end-of-support dates.

### 23.5. Final Quotation Requirements

The supplier must provide a consolidated Bill of Materials containing:

- Equipment name.
- Manufacturer.
- Exact model number.
- Manufacturer part number.
- Quantity.
- Unit price.
- Total price.
- Required accessories.
- Installation costs.
- Software licensing costs.
- Subscription costs.
- Warranty and support costs.
- Delivery time.
- Compatibility confirmation.
- Product lifecycle status.

### 23.6. Factory Assembly Priority

The procurement priority shall be:

1. Factory assembled and manufacturer-configured equipment.
2. Authorized supplier assembled and tested equipment.
3. Individual components with complete compatibility validation.

The supplier must not charge separately for components already included in a factory assembled configuration.

All alternative component lists are fallback options and must not be added to the primary order simultaneously.

### 23.7. Procurement Classification

| Category | Procurement Status |
|---|---|
| GPU Servers | Required, pending complete configuration validation |
| Virtualization Servers | Required, pending lifecycle and configuration validation |
| Core Network | Required, supported model confirmation |
| Training Network | Required, supported model confirmation |
| NAS & Backup | Required, capacity and retention validation |
| GPU Compute Fabric | Optional, workload-dependent |
| NAS Expansion | Optional, capacity-dependent |
| Workstations | Required |
| Power & Cooling | Required, engineering assessment pending |
| Presentation Equipment | Required |
| Welfare Equipment | Required |
| AI Subscriptions | Required, institutional approval |
| Starlink | Conditional on legal and institutional approval |

---

## 24. Final Procurement Approval

### 24.1. Purchase Approval Conditions

No purchase order may be issued until the supplier confirms the complete BOM and system compatibility in writing.

### 24.2. Final Delivery Scope

The final quotation must include:

- Computing infrastructure.
- GPU servers.
- Virtualization servers.
- Network infrastructure.
- Storage infrastructure.
- Independent backup infrastructure.
- Workstations.
- Racks and mounting accessories.
- Power infrastructure.
- Cooling infrastructure.
- Installation tools.
- Spare parts.
- Software and services.
- Presentation equipment.
- Printing equipment.
- Equipment storage.
- Welfare equipment.
- Environmental equipment.
- Starlink connectivity, subject to approval.
- AI subscriptions.
- Internet services.
- Installation and integration.
- Warranty and technical support.

### 24.3. Final Acceptance

All hardware, software, subscriptions, installation accessories and required services must be included in the final quotation.

The complete infrastructure must be delivered in a compatible, documented and operational state.

### 24.4. Final Order Status

**Preferred Procurement Method:** Factory Assembled & Fully Configured Systems.

**Alternative Procurement Method:** Authorized Supplier Assembly with Written Compatibility Validation.

**Final Order Status:** Pending Technical Validation and Procurement Approval.

### 24.5. Detailed Engineering Design & Compatibility Validation

Before issuing the purchase order, the supplier must submit:

- Final manufacturer-validated server configurations.
- Exact part-number-level BOM.
- Hardware lifecycle and support matrix.
- Physical network connection matrix.
- Network port allocation.
- Storage capacity and performance assessment.
- Backup retention and recovery requirements.
- Rack layout and weight distribution.
- Electrical load and power redundancy assessment.
- Cooling and airflow assessment.
- Software licensing and annual operating costs.
- Installation and commissioning plan.
- Hardware and software acceptance test plan.
- Final warranty and support schedule.

**Final approval requires written confirmation from the supplier and the university's responsible technical and facilities teams.**
