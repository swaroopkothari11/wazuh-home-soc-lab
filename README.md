# wazuh-home-soc-lab
Home SOC Lab: Wazuh SIEM & SSH Brute-Force Detection

Environment: Wazuh v5.0.0 | Ubuntu Linux | Oracle VM VirtualBox

Overview

I built a home Security Operations Center (SOC) lab to practice log monitoring, alert triage, and automated incident response. Using Wazuh v5.0.0 as the SIEM and an Ubuntu virtual machine as the monitored endpoint, I simulated an SSH brute-force attack, investigated the alerts in the Wazuh dashboard, and verified that Wazuh's active response blocked the attacker's IP.

Lab Setup

Both virtual machines run inside Oracle VM VirtualBox on an isolated NAT Network (10.0.2.0/24):
• SIEM Server: Wazuh v5.0.0 OVA (4 GB RAM), accessed from the host browser via port forwarding (127.0.0.1:8443).
• Target Endpoint: Ubuntu Server (Target-Ubuntu) running OpenSSH and the Wazuh agent.

VirtualBox Environment

Wazuh Server & Web Interface

Attack Simulation: SSH Brute-Force

To generate realistic authentication alerts, I ran repeated failed SSH login attempts against Target-Ubuntu (mapped to MITRE ATT&CK T1110 - Brute Force).

Alert Triage & Log Investigation

In the Wazuh Threat Hunting module, the failed login spike triggered authentication failure alerts (Rule 5710 / 5551).

Security Events Overview


Raw Alert Document Details

Checking the JSON event log confirmed the source IP address, targeted username, rule level, and timestamp:

Active Response & Remediation

Wazuh's Active Response module triggered the firewall-drop script once the brute-force rule threshold was hit, adding an iptables rule on Target-Ubuntu to drop traffic from the attacking IP.
