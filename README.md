[README.md](https://github.com/user-attachments/files/35763750/README.md)
# SNMP Monitoring Project: PRTG, Wireshark & MikroTik CHR

A lab project that sets up SNMP monitoring with **PRTG**, then captures and analyzes the SNMP traffic with **Wireshark** (SNMPv2c requests/responses, GetBulk, traps, and encrypted SNMPv3).

> Full report with screenshots: [`report/SNMP_PRTG.pdf`](report/SNMP_PRTG.pdf)

## Team

| Name | Role |
|------|------|
| _Member 1_ | |
| _Member 2_ | |
| _Member 3_ | |

## Lab Setup

| Role | Device | IP Address |
|------|--------|-----------|
| Management station | Windows 10 host (PRTG + Wireshark) | `192.168.56.1` |
| Agent 1 | MikroTik CHR router (RouterOS 7.25) | `192.168.56.10` |
| Agent 2 | Windows 10 VM | `192.168.56.20` |

- **Capture interface:** VMware Network Adapter VMnet1
- **SNMP version used for the analysis table:** v2c
- **Tools:** PRTG Network Monitor, Wireshark, iReasoning MIB Browser

## Project Stages

1. **Agents:** enable SNMP on the CHR router and the Windows VM, and query them with iReasoning MIB Browser.
2. **PRTG monitoring:** add the devices and sensors (ping, CPU, memory, disk, traffic, uptime) and build a live map.
3. **Capture & analyze:** capture SNMP traffic in Wireshark and decode the messages.
4. **Traps:** configure the router to send linkUp/linkDown traps to the station.

## Results: SNMP Operations (v2c)

| Operation | request-id | OID (name) | Value returned | Packets |
|-----------|-----------|------------|----------------|---------|
| GetRequest + Response | 859774210 | `1.3.6.1.2.1.1.5.0` (sysName.0) | `CHR` | #287 / #288 |
| GetNextRequest + Response | 859774216 | Request: `1.3.6.1.2.1.1.5.0` (sysName.0), Response: `1.3.6.1.2.1.1.6.0` (sysLocation.0) | `lab` | #333 / #334 |
| GetBulkRequest + Response | 859774222 | Request: `1.3.6.1.2.1.1.7.0` (sysServices.0), non-repeaters 0, max-repetitions 10. First returned: `1.3.6.1.2.1.2.1.0` (ifNumber.0) | `3` (10 variable-bindings: ifNumber, ifIndex 1-3, ifDescr `lo` / `ether1` / `ether2`, ...) | #359 / #360 |
| Trap (linkDown) | 930964409 | `snmpTrapOID.0` = `1.3.6.1.6.3.1.1.5.3` (linkDown) | ifIndex.3 (ether2), ifAdminStatus.3 = 2 (down), ifOperStatus.3 = 2 (down) | #574 (`trap.pcapng`) |

**Observations**

- Each Response carries the **same request-id** as its request.
- GetNext returns the OID that **follows** the one requested (sysName.0 → sysLocation.0).
- GetBulk returns **many values in a single Response**.
- The Trap is sent by the router on its own (SNMPv2-Trap, PDU type `A7`) and has **no Response**.
- A matching **linkUp** trap is packet #595 in `trap.pcapng` (request-id 435258416, snmpTrapOID `1.3.6.1.6.3.1.1.5.4`, ifOperStatus = 1).

## Community String & Ports

| Item | Finding |
|------|---------|
| Community string | `saeed`, visible in **clear text** in every SNMPv2c packet (ASCII `73 61 65 65 64`) |
| Requests | Destination UDP **161** (e.g. `192.168.56.1:60360` → `192.168.56.10:161`, packet #287) |
| Responses | Source UDP **161** |
| Traps | Destination UDP **162** (`192.168.56.10` → `192.168.56.1:162`) |
| SNMPv3 | User `snmpuser`, authPriv. Payload is **encrypted** (from packet #56), so no community or values are readable |

> **Security takeaway:** SNMPv1/v2c send the community string in plain text, so anyone sniffing the network can read it. SNMPv3 with authentication and encryption fixes this.

## Packet Bytes: GetRequest for sysName.0 (packet #287)

```
30 28 02 01 01 04 05 73 61 65 65 64 A0 1C 02 04 33 3F 1D 02 02 01 00 02 01 00
30 0E 30 0C 06 08 2B 06 01 02 01 01 05 00 05 00
```

| Bytes | Meaning |
|-------|---------|
| `30 28` | SEQUENCE: the whole SNMP message, length 40 bytes |
| `02 01 01` | INTEGER: version = 1 (SNMPv2c; v1 = 0) |
| `04 05 73 61 65 65 64` | OCTET STRING: community = `saeed` |
| `A0 1C` | PDU type `A0` = GetRequest (`A1` GetNext, `A2` Response, `A5` GetBulk, `A7` v2 Trap), length 28 |
| `02 04 33 3F 1D 02` | INTEGER: request-id = `0x333F1D02` = 859774210 |
| `02 01 00` / `02 01 00` | error-status = 0 (noError), error-index = 0 |
| `30 0E 30 0C` | variable-bindings list, then one variable-binding |
| `06 08 2B 06 01 02 01 01 05 00` | OBJECT IDENTIFIER: `1.3.6.1.2.1.1.5.0` (sysName.0). `2B` encodes `1.3` |
| `05 00` | NULL: no value yet, because this is a request |

The Response (#288) has the same layout with PDU type `A2` and the value `04 03 43 48 52` (OCTET STRING `"CHR"`) instead of NULL. Its request-id `33 3F 1D 02` is identical.

## PRTG Monitoring

- Devices: **Windows-VM**, **CHR-Router**, **CHR-v3** (SNMPv3).
- Sensors: Ping, SNMP CPU load, memory, disk free, interface traffic (ether1, ether2, Ethernet0), SNMP uptime, hardware status.
- A one-screen **map** shows live 2-hour graphs and status icons for both devices.
- The report also shows the yellow **warning** state on the CHR sensors.

## Router SNMP Configuration (MikroTik CHR)

```
/snmp print
  enabled: yes
  contact: student
  location: lab
  trap-target: 192.168.56.1
  trap-community: saeed
  trap-version: 2
  trap-generators: interfaces
  trap-interfaces: all
```

## Repository Structure

```
snmp-project/
├── README.md
├── report/
│   └── SNMP_PRTG.pdf       # full report with screenshots
└── captures/               # Wireshark captures
    ├── SNMP_Project.pcapng # GetRequest / GetNext / GetBulk / SNMPv3
    └── trap.pcapng         # linkDown / linkUp traps
```

## Useful Wireshark Filters

| Filter | Purpose |
|--------|---------|
| `snmp` | All SNMP packets |
| `udp.port == 161` | Requests and responses |
| `udp.port == 162` | Traps |
| `snmp.community == "saeed"` | Packets using our community string |
| `snmp.request_id == 859774210` | Match a request with its response |
