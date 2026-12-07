# VLAN and Subnet Notes

## Source labels

- **Verified from GNS3 topology** — the value appears in the saved project's canvas annotations.
- **Documented in PPTX/DOCX only** — the value appears in the project materials but is not verified by a device configuration.
- **Unverified / requires confirmation** — the source materials are incomplete or disagree.

## Access VLANs

The `/24` access networks below appear in both the GNS3 annotations and the DOCX. They are marked **Verified from GNS3 topology** and are consistent with the DOCX.

### HQ

| VLAN | Department | Subnet |
|---:|---|---|
| 10 | Finance | `192.168.1.0/24` |
| 20 | Marketing | `192.168.2.0/24` |
| 30 | Sales | `192.168.3.0/24` |
| 40 | HR | `192.168.4.0/24` |
| 50 | IT | `192.168.5.0/24` |

### Secondary

| VLAN | Department | Subnet |
|---:|---|---|
| 10 | IT | `10.1.1.0/24` |
| 20 | HR | `20.1.1.0/24` |
| 30 | Marketing | `30.1.1.0/24` |
| 40 | Sales | `40.1.1.0/24` |
| 50 | Finance | `50.1.1.0/24` |

The department-to-VLAN mapping is site-specific. Do not treat VLAN 10 as a single department across the whole design.

## Gateway addressing

**Documented in PPTX/DOCX only:**

- DSW-1 SVI: `.254` in each subnet
- DSW-2 SVI: `.253` in each subnet
- HSRP virtual gateway: `.100`

These addresses are not verified against switch configurations. The repository contains no running configuration or `show` output.

## HSRP roles

**Unverified / requires confirmation.**

The PPTX says DSW-1 is active for VLANs 10/20/30 and DSW-2 is active for VLANs 40/50. The DOCX says DSW-1 is active for VLANs 10/20 at HQ, with DSW-2 active for VLANs 30/40/50. It also gives a different split for the Secondary site.

Do not publish a single HSRP role table until the source is confirmed.

## STP priorities

**Unverified / requires confirmation.**

The DOCX contains a repeated STP section with different priority assignments. The PPTX only states that priorities were tuned to match the HSRP roles. No switch configuration is available to resolve the difference.

## Point-to-point annotations

The GNS3 canvas contains several `/30` annotations for inter-device links.

- **Verified from GNS3 topology:** `11.1.1.0/30` is annotated on the HQ side.
- **Documented in PPTX/DOCX only:** the HQ distribution pair uses `11.1.1.1/30` and `11.1.1.2/30` on a Layer-3 EtherChannel.
- **Verified from GNS3 topology:** `11.2.2.0/30` is annotated on the Secondary side.
- **Unverified / requires confirmation:** the remaining `/30` annotations and their device-to-link mapping. At least one `/30` label appears on both sites, and the DOCX does not explain each one.

## What is not included

- Device startup configurations
- `show running-config` output
- FortiGate configuration exports
- IPsec pre-shared keys or other tunnel secrets
- VMware virtual machine files
- Cisco or FortiGate firmware images

Without those files, this repository can document the intended addressing plan but cannot prove the live configuration.
