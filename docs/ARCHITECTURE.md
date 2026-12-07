# Architecture Notes

This document describes what can be established from the saved GNS3 project, `Depi_Project_backup6.gns3`. It does not describe a live lab.

## Source labels

- **Verified from GNS3 topology** — directly present in the saved project.
- **Documented in PPTX/DOCX only** — stated in the original project materials, but not independently verified here.
- **Unverified / requires confirmation** — the source materials are incomplete or disagree.

## Scope

The backup contains node definitions, links, canvas annotations, and host-side bridge mappings. It does not contain device startup configurations, IOS images, FortiGate images, or the VMware virtual machine.

The node names in the backup are generic (`l3-sw1`, `switch1`, `PC1`, and so on). The DOCX describes DSW-1, DSW-2, and Core switches, but does not provide a complete mapping from those roles to the GNS3 node names.

## Node inventory

| Type | Count | Nodes |
|---|---:|---|
| FortiGate QEMU VM | 4 | `FortiGate7.0.9-1` through `FortiGate7.0.9-4` |
| Cisco IOU switch | 16 | `l3-sw1`–`l3-sw6`, `switch1`–`switch10` |
| VPCS host | 20 | `PC1`–`PC20` |
| Ethernet switch | 2 | `Switch1`, `Switch2` |
| Cloud bridge | 7 | `Cloud1`–`Cloud7` |
| Cisco 7200 router | 3 | `R1`–`R3` |
| VMware VM | 1 | Windows Server 2019 |

**Verified from GNS3 topology:** the saved project has 53 nodes and 67 links.

## Site structure

The DOCX labels the two sides of the design as HQ and Secondary. The GNS3 canvas annotations match that split: the `192.168.x.0/24` access networks are on the HQ side, and the `10.1.1.0/24` through `50.1.1.0/24` networks are on the Secondary side.

### HQ

- Five access switches, each with two VPCS hosts.
- A pair of L3 switches connected to the access switches.
- Two parallel links between the L3 pair.
- A third L3 switch connected to both members of the pair.
- Two FortiGate VMs connected to that third L3 switch and cross-connected to each other on Port5/Port6.
- Cloud bridge nodes attached to the FortiGate interfaces.
- One Ethernet switch connected to a Cloud bridge.

### Secondary

- The same access/distribution/core pattern as HQ.
- Five access switches with two VPCS hosts each.
- A cross-connected pair of L3 switches.
- A third L3 switch connected to the pair and to both FortiGates.
- Two FortiGate VMs cross-connected on Port5/Port6.
- Cloud bridge nodes attached to the FortiGate interfaces.
- An Ethernet switch connected to a Cloud bridge.
- A VMware-hosted Windows Server 2019 node attached to one FortiGate. Its role is not documented.

## Link structure

**Verified from GNS3 topology:**

- Each access switch connects to both L3 switches in its site pair.
- Each L3 pair has two parallel inter-switch links.
- Each L3 pair connects to the site's third L3 switch.
- The third L3 switch connects to both FortiGate VMs at that site.
- The FortiGate pairs are cross-connected on Port5 and Port6.
- Cloud nodes provide host-side bridge connections.
- `R1`, `R2`, `R3`, and `Cloud7` have no links in the saved topology.

The DOCX describes the inter-switch links as a Layer-3 EtherChannel and gives `11.1.1.0/30` for the HQ pair. A `11.2.2.0/30` annotation appears on the Secondary side of the canvas.

**Unverified / requires confirmation:** the exact mapping of the `/30` annotations to individual links. At least one `/30` label appears on both sites, and the DOCX does not explain each annotation.

## What the documents claim

The PPTX and DOCX describe:

- VTP domains and server/client modes
- STP priority tuning
- 802.1Q trunks with DTP modes
- Port security on access ports
- HSRP gateway redundancy
- A Layer-3 EtherChannel between distribution switches
- OSPF Area 0
- FortiGate LAN, WAN, and management interfaces
- FortiGate firewall policies and security profiles
- A site-to-site IPsec VPN
- Active-passive FortiGate HA

These are **documented in PPTX/DOCX only**. No device configuration is present in this repository, so none of them can be verified from the saved topology.

## Known source conflicts

- **HSRP:** the PPTX assigns DSW-1 to VLANs 10/20/30; the DOCX assigns DSW-1 to VLANs 10/20 at HQ.
- **STP:** the DOCX repeats the STP section with different priority splits.
- **VLAN naming:** the department assigned to each VLAN changes between HQ and Secondary.
- **Device naming:** the DOCX role names are not mapped to the generic IOU node names.

These items are labeled **Unverified / requires confirmation** in the README and VLAN notes.

## Open questions

1. Which IOU nodes correspond to DSW-1, DSW-2, and the Core switch?
2. Which HSRP active/standby split is authoritative?
3. Which `/30` annotation belongs to each inter-device link?
4. What is the Windows Server 2019 node used for?
5. Were `R1`–`R3` intended for a later phase, or are they leftovers?

Until these are confirmed, the documentation should not assign them a definite role.
