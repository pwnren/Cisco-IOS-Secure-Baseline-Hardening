# Cisco IOS/IOS XE Industrial OT/ICS Baseline

Cisco IOS and IOS XE security hardening reference configurations for industrial Operational Technology (OT) and Industrial Control System (ICS) networks.

Designed primarily for Purdue Levels 1–3, this baseline prioritizes availability, integrity, and confidentiality while maintaining industrial process reliability, network resilience, and operational safety.

## Security Modules

| Module | Description |
|---|---|
| Management Plane & AAA | Secure SSH, centralized authentication, local emergency access, and management plane restrictions. |
| Layer 2 Discovery & Telemetry | Scoped CDP/LLDP, centralized Syslog, SNMPv3, configuration auditing, and time synchronization. |
| Industrial Layer 2 Protection | Port security, BPDU Guard, Root Guard, UDLD, spanning tree, and industrial redundancy considerations. |
| VLAN & VRF Segmentation | Purdue-aligned network segmentation, routing isolation, and firewall-controlled communication boundaries. |

## Industrial Design Considerations

- Availability and integrity focused security controls.
- Emergency administrative access during centralized authentication outages.
- Restrict mode port security to reduce unnecessary interface shutdowns.
- Selective Layer 2 discovery on trusted industrial interfaces.
- Topology specific redundancy using Rapid PVST+, REP, or MRP where supported.
- Centralized security monitoring and configuration change auditing.
- Process-specific storm control and control plane protection.
- Network segmentation supporting Purdue Model and ISA/IEC 62443 zones and conduits.

## Reference Configuration

[`ios-ot-secure-baseline.cfg`](./ios-ot-secure-baseline.cfg) — Combined industrial Cisco IOS/IOS XE baseline template.

Individual configuration modules are provided for selective implementation based on platform capabilities, network architecture, and operational requirements.

## Deployment Requirements

- Replace all configuration placeholders securely.
- Verify platform and firmware compatibility.
- Evaluate industrial protocol and process availability requirements.
- Validate configuration changes in a representative test environment.
- Maintain configuration backups and rollback procedures.
- Implement changes through approved maintenance windows.
- Verify operational functionality before saving configuration changes.

## Disclaimer

These configurations are engineering references, not production ready configurations or formal compliance certifications. All controls must be evaluated against the operational, security, availability, and safety requirements of the target industrial environment.

## License

MIT License.
