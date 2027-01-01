# ICS Security Lab: Securing a Chemical Treatment Unit

A four-person course project that assesses and hardens a simulated desalination plant's chemical treatment unit, using the [GRFICSv3](https://github.com/Fortiphyd/GRFICSv3) lab by Fortiphyd Logic.

## My Role

Team Leader and Network Security Engineer:

- Deployed the lab (VirtualBox, Docker, GRFICSv3)
- Configured the firewall rules and tested connectivity
- Changed default passwords and reviewed PLC security settings
- Ran the unapproved PLC program scenario and handled the firewall response to the rogue device

Monitoring, incident response and compliance work was led by teammates.

## Architecture

![Zones and allowed connection](screenshots/architecture.png)

## Security Controls

- **Segmentation:** replaced an allow-all firewall rule with one allowed connection (HMI to PLC, Modbus TCP 502) and explicit rejects between the zones
- **Credentials:** removed default passwords on the PLC, HMI, firewall and engineering workstation
- **Detection:** added three [custom Suricata rules](suricata/local.rules) based on a Modbus traffic baseline
- **Recovery:** backed up the PLC program with a SHA-256 fingerprint and tested restoring it (5 min 48 s)
- **Compliance:** assessed gaps against NCA OTCC-1:2022

| Before | After |
|---|---|
| ![Allow-all rule](screenshots/firewall-before.png) | ![Restricted rules](screenshots/firewall-after.png) |

## Incident Exercises

| Scenario | Prevented | Detected |
|---|---|---|
| Unapproved set-point write from the HMI | No | Yes, IDS and change log |
| Login with old default passwords | Yes | No, no usable logs |
| Unapproved PLC program upload | No | Yes, manual hash check only |
| Unknown device in the DMZ | Yes, firewall | Yes, IDS |

![IDS alerts for the unknown device](screenshots/ids-alerts.png)
![PLC program integrity check](screenshots/integrity-check.png)

## Limitations

- The IDS cannot see traffic inside the process network.
- Rule 1000001 could not be triggered in this setup.
- Rule 1000002 watches port 502 only, so an attempt on port 8080 raised no alert.
- Proposed next steps: central logging (Wazuh), an IDS sensor inside the process network and automated integrity checks.

## Tools

GRFICSv3, VirtualBox, Docker, OpenPLC, Scada-LTS, Suricata, Nmap, Wireshark, tcpdump, Modbus TCP

*All testing was done in an isolated lab for educational purposes.*
