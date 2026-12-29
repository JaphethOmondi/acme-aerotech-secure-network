# Acme AeroTech Secure Network Redesign

A group coursework project (Group 8) redesigning a flat network for a fictional aerospace manufacturer.

## Before
![Starter network](diagrams/starter-network.png)

Single flat subnet, one router, firewall and switch, plain FTP.

## After
![Redesigned network](diagrams/redesigned-network.jpeg)

- Nine VLANs, including a DMZ on its own firewall interface
- Active/passive firewalls (IDS/IPS) and core switches, dual ISP, UPS
- SFTP, WPA3-Enterprise, SIEM + EDR

## Contents
- `docs/` architecture report (Markdown, Word, PDF)
- `config/firewall-rules.csv` proposed firewall policy
- `diagrams/` before and after

## Status
Design only: the rules are not configured or tested. See section 7 of the report for limitations.

## Licence
MIT (see `LICENSE`). The starter diagram is course material and is not covered.
