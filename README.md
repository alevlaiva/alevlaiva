<img src="./banner-cloud.svg" alt="Two floating citadels joined by a bridge of light above a sea of clouds" width="100%"/>

## About Me

I come from systems administration: Linux, Windows, Active Directory and virtualization. During my internship at Solutel I administered a 3-node Proxmox cluster with high availability, and centralized the logs of a client's three sites with Graylog, Wazuh and Grafana. The custom detection rules I wrote there caught a brute-force attempt against a client.

Now I'm taking that experience to the cloud. I built [Azure Secure Infrastructure](https://github.com/alevlaiva/azure-secure-infrastructure) with Terraform and Azure DevOps, following the same ideas I care about as a sysadmin: least privilege, no passwords lying around, and knowing when something breaks before someone has to tell me.

In my free time I enjoy learning new tech, and the way I learn best is by building it myself.

## Featured Project

**[Azure Secure Infrastructure](https://github.com/alevlaiva/azure-secure-infrastructure)**<br>
A website on two servers in Azure, built with Terraform and deployed through an Azure DevOps pipeline.

- **No stored secrets:** the pipeline signs in to Azure with a short-lived token (OIDC), so there's no password or key to leak.
- **It survives losing a server:** the two VMs are in different availability zones behind a Load Balancer. I stopped one and the other kept answering.
- **No public SSH:** the VMs have no public IP, and I only get in through Azure Bastion with my Microsoft Entra ID account.
- **It tells me when it breaks:** I stopped the web servers on purpose to test the Azure Monitor alerts, and they fired. They're configured to reach me by email and Slack.
- **Nothing is deployed without review:** every infrastructure change is scanned and planned first, and then waits for my approval.

## Tech Stack

<table align="center">
<tbody><tr>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/azure/azure-original.svg" width="42" height="42" alt="Azure"/><br><sub><b>Azure</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original.svg" width="42" height="42" alt="Terraform"/><br><sub><b>Terraform</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/azuredevops/azuredevops-original.svg" width="42" height="42" alt="Azure DevOps"/><br><sub><b>Azure DevOps</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="42" height="42" alt="Linux"/><br><sub><b>Linux</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg" width="42" height="42" alt="Windows"/><br><sub><b>Windows</b></sub></td>
</tr></tbody>
<tbody><tr>
  <td align="center" width="105"><img src="https://img.icons8.com/color/96/active-directory.png" width="42" height="42" alt="Active Directory"/><br><sub><b>Active Directory</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.simpleicons.org/proxmox/E57000" width="42" height="42" alt="Proxmox VE"/><br><sub><b>Proxmox VE</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="42" height="42" alt="Docker"/><br><sub><b>Docker</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/grafana/grafana-original.svg" width="42" height="42" alt="Grafana"/><br><sub><b>Grafana</b></sub></td>
  <td align="center" width="105"><img src="https://img.icons8.com/fluency/96/sql.png" width="42" height="42" alt="SQL"/><br><sub><b>SQL</b></sub></td>
</tr></tbody>
<tbody><tr>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original.svg" width="42" height="42" alt="Jira"/><br><sub><b>Jira</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/confluence/confluence-original.svg" width="42" height="42" alt="Confluence"/><br><sub><b>Confluence</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/powershell/powershell-original.svg" width="42" height="42" alt="PowerShell"/><br><sub><b>PowerShell</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.simpleicons.org/gnubash/4EAA25" width="42" height="42" alt="Bash"/><br><sub><b>Bash</b></sub></td>
  <td align="center" width="105"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="42" height="42" alt="Git"/><br><sub><b>Git</b></sub></td>
</tr></tbody>
</table>

## Certifications

- [Cisco Certified Support Technician Cybersecurity](https://www.credly.com/badges/30d65929-4220-450a-8f04-8a9f5aef1b9d/public_url)
- [Fortinet Certified Associate Cybersecurity](https://www.credly.com/badges/3858d09d-c4cd-4689-bfe3-982a3b76177b/public_url)
