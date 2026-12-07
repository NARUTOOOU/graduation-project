# DEPI Enterprise Network Security Lab

**Academic team graduation project · GNS3 · Cisco Layer 2/3 switching · FortiGate firewalls**

This repository preserves the original DEPI graduation-project materials and adds a documentation layer for the saved GNS3 topology. It is an educational archive, not a production network or a deployable configuration bundle.

[Architecture](docs/ARCHITECTURE.md) · [VLAN and subnet notes](docs/VLANS-AND-SUBNETS.md) · [Topology diagram](docs/assets/topology.svg)

> **Status:** educational archive. The GNS3 topology is preserved; device configurations are not included.

![GNS3 topology generated from the saved project](docs/assets/topology.svg)

## Source labels

Technical statements in this repository use three labels:

- **Verified from GNS3 topology** — directly present in `Depi_Project_backup6.gns3`.
- **Documented in PPTX/DOCX only** — stated in the original project materials, but not independently verified here.
- **Unverified / requires confirmation** — the source materials are incomplete or disagree.

## At a glance

| Item | Detail | Source |
|---|---|---|
| Sites | HQ and Secondary | **Documented**; GNS3 annotations match the split |
| Saved topology | 53 nodes, 67 links | **Verified from GNS3 topology** |
| Access layer | 5 access switches per site, 2 VPCS hosts per switch | **Verified from GNS3 topology** |
| Distribution | A pair of L3 switches per site, cross-connected | **Verified from GNS3 topology** |
| Firewalls | Four FortiGate 7.0.9 VMs, two per site | **Verified from GNS3 topology** |
| Firewall HA | Active-passive pair, cross-connected on Port5/Port6 | Pair links **verified**; HA configuration **documented only** |
| VLANs | Five per site | **Verified from GNS3 annotations; matches DOCX** |
| Device configurations | Not included in this repository | **Verified from repository contents** |

## Repository contents

| Path | Description |
|---|---|
| `DEPI presentation[1].pptx` | Original 22-slide project presentation. Preserved unchanged. |
| `Depi_Project_backup6.gns3` | Original GNS3 project backup. Preserved unchanged. |
| `Network Documentation Project DEPI[1].docx` | Original design and configuration write-up. Preserved unchanged. |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | What the topology contains and what it does not prove. |
| [`docs/VLANS-AND-SUBNETS.md`](docs/VLANS-AND-SUBNETS.md) | VLAN, subnet, SVI, and HSRP notes with source labels. |
| [`docs/assets/topology.svg`](docs/assets/topology.svg) | Diagram generated from the node coordinates and links in the GNS3 backup. |

## Topology summary

The saved project contains two mirrored sites:

- **HQ** uses the `192.168.x.0/24` access networks.
- **Secondary** uses `10.1.1.0/24` through `50.1.1.0/24`.

Each site has five access switches, each connected to two VPCS hosts. The access switches are dual-homed to a pair of L3 switches. That pair is cross-connected and connects onward to a third L3 switch, which connects to both FortiGate firewalls. The two FortiGates at each site are cross-connected on Port5 and Port6.

The topology also includes Cloud bridge nodes, a VMware-hosted Windows Server 2019 node, and three Cisco 7200 routers that are present but unconnected in the saved project.

## VLAN and subnet plan

All `/24` entries below appear in both the GNS3 drawing annotations and the DOCX.

| Site | VLAN | Department | Subnet |
|---|---:|---|---|
| HQ | 10 | Finance | `192.168.1.0/24` |
| HQ | 20 | Marketing | `192.168.2.0/24` |
| HQ | 30 | Sales | `192.168.3.0/24` |
| HQ | 40 | HR | `192.168.4.0/24` |
| HQ | 50 | IT | `192.168.5.0/24` |
| Secondary | 10 | IT | `10.1.1.0/24` |
| Secondary | 20 | HR | `20.1.1.0/24` |
| Secondary | 30 | Marketing | `30.1.1.0/24` |
| Secondary | 40 | Sales | `40.1.1.0/24` |
| Secondary | 50 | Finance | `50.1.1.0/24` |

The department-to-VLAN mapping differs between sites. VLAN 10 is Finance at HQ but IT at Secondary; VLAN 50 is IT at HQ but Finance at Secondary.

**Documented in PPTX/DOCX only:** DSW-1 uses `.254` as the SVI address, DSW-2 uses `.253`, and HSRP uses a virtual gateway at `.100`. These values are not verified by device configurations in this repository.

## Documented design topics

| Topic | Status | Notes |
|---|---|---|
| VTP, 802.1Q trunks, DTP | Documented in PPTX/DOCX only | No switch configuration is included. |
| STP priorities | Unverified / requires confirmation | The DOCX repeats the STP section with different priority splits. |
| Port security | Documented in PPTX/DOCX only | No switch configuration is included. |
| HSRP | Unverified / requires confirmation | The PPTX and DOCX disagree on active VLAN assignments. |
| L3 EtherChannel | Documented in PPTX/DOCX only | The GNS3 topology shows parallel inter-switch links. |
| OSPF Area 0 | Documented in PPTX/DOCX only | No routing configuration is included. |
| FortiGate interfaces, policies, security profiles | Documented in PPTX/DOCX only | No FortiGate configuration is included. |
| IPsec VPN between sites | Documented in PPTX/DOCX only | No tunnel configuration is included. |
| Active-passive HA | Documented in PPTX/DOCX only | The topology shows the firewall pairs; HA state is not verifiable here. |

The original documents describe a working design. This repository cannot independently confirm that the configurations were applied or that every service was operational, because the device startup configurations and project runtime files are not included.

## Opening the lab

1. Use a compatible GNS3 2.2.x installation. The backup was saved with GNS3 `2.2.54`.
2. Open `Depi_Project_backup6.gns3`.
3. Supply your own licensed Cisco IOU, Cisco 7200, FortiGate QEMU, and VMware Windows Server images. They are not included.
4. Remap the Cloud nodes to your own host adapters and relink the VMware VM.
5. Expect missing startup configurations. Rebuild any documented settings yourself.

The backup references images and host-side interfaces from the original machine, so it will not run unchanged on another workstation.

## Security and provenance

The original academic files contain lab-only credentials and personal attribution. Treat any credential in them as exposed and do not reuse it.

This notice does **not** remove the exposure from the published originals. Removal would require replacing or deleting those files, which is outside the scope of this documentation branch. The originals are preserved unchanged.

No production secrets were found in the GNS3 backup. It does contain topology metadata and a local path from the original machine; do not copy that path into new documentation.

## Attribution

Team graduation project for the Digital Egypt Pioneers Initiative (DEPI). Original attribution is preserved inside the PPTX and DOCX.
