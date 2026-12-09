> [!NOTE]
> **Legacy source repository.** The maintained report now lives in the consolidated [LetsDefend portfolio — Network Packet Analysis](https://github.com/sudoroot-ux/LetsDefend/tree/main/labs/network-security/network-packet-analysis). Original files and Git history are retained here for provenance.

# Network Packet Analysis

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/network-forensics/network-packet-analysis). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Packet analysis and protocol reconstruction. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_Network_Packet_Analysis_Writeup.pdf)

## Executive summary

The report records an initial unsuccessful filter, frame 2580 and stream 28, then a decoded HTTP view; it also examines Kerberos traffic and a service principal.

## Scope and evidence

- Evidence source: Wireshark, tcpdump and NetworkMiner screenshots.
- Original report: linked above; preserved unchanged.

## Investigation approach

Start with protocol and endpoint discovery; refine display filters; follow the appropriate decoded stream; correlate packet fields with extracted artefacts.

## Defensive interpretation

Raw TCP data and decoded application views are not interchangeable; protect credentials in any public evidence.

## Limitations and confidence

Seven visible lesson questions and eleven distinct quiz questions; capture files and final score unavailable.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.
