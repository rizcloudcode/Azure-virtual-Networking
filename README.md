# Azure Virtual Networking Deployment

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge\&logo=microsoftazure\&logoColor=white)
![Networking](https://img.shields.io/badge/Azure%20Virtual%20Networking-0089D6?style=for-the-badge)
![DNS](https://img.shields.io/badge/Azure%20DNS-0078D4?style=for-the-badge)
![Cloud](https://img.shields.io/badge/Cloud-Infrastructure-blue?style=for-the-badge)

A hands-on Microsoft Azure networking project demonstrating the deployment and configuration of Azure Virtual Networking services, including Virtual Networks, Subnets, ARM Template deployment, Public DNS, and Private DNS.

This project simulates common networking tasks performed by Cloud Infrastructure, Cloud Operations, and Azure Administrators in enterprise environments.

---

## Project Overview

This project demonstrates the implementation of Azure networking resources using the Azure Portal.

The deployment includes creating a Resource Group, configuring a Virtual Network with multiple subnets, deploying Azure resources using an ARM Template, configuring Public DNS for external name resolution, implementing Azure Private DNS for internal communication, and validating DNS functionality using PowerShell.

---

## Architecture

```text
                Internet
                    │
             Azure Public DNS
                    │
             CoreServicesVNet
              ├───────────────┐
              │               │
 SharedServicesSubnet   DatabaseSubnet
              │
      Azure Private DNS
              │
        Private DNS Records
```

## Project Objectives

* Deploy Azure networking resources
* Configure Virtual Networks and multiple subnets
* Implement Infrastructure as Code using ARM Templates
* Configure Azure Public DNS
* Configure Azure Private DNS
* Validate DNS resolution using PowerShell
* Understand enterprise Azure networking fundamentals

---

## Technologies Used

* Microsoft Azure
* Azure Resource Groups
* Azure Virtual Network (VNet)
* Azure Subnets
* Azure DNS (Public DNS)
* Azure Private DNS
* Azure Resource Manager (ARM)
* Windows PowerShell
* nslookup

---

## Implementation

## 1. Resource Group Creation

Created a dedicated Azure Resource Group to logically organize networking resources.

![](images/01-resource-group.png)

---

## 2. Azure Virtual Network Deployment

Created the CoreServices Virtual Network to provide isolated cloud networking.

![](images/02-virtual-network-created.png)

---

## 3. Subnet Configuration

Configured multiple subnets to separate workloads and improve network organization.

![](images/03-subnets-configured.png)

---

## 4. ARM Template Deployment

Successfully deployed Azure resources using an Azure Resource Manager (ARM) Template.

![](images/04-arm-template-deployment.png)

---

## 5. Public DNS Verification

Verified successful DNS resolution using PowerShell and the **nslookup** utility.

![](images/05-public-dns-verification.png)

---

## 6. Azure Private DNS Zone

Configured an Azure Private DNS Zone to enable internal hostname resolution.

![](images/06-private-dns-zone.png)

---

## 7. Private DNS Record Configuration

Created an A Record inside the Private DNS Zone for internal resource resolution.

![](images/07-private-dns-records.png)

---

## Skills Demonstrated

* Azure Virtual Networking
* Virtual Network Design
* Subnet Configuration
* Azure Resource Group Management
* Infrastructure as Code (ARM Templates)
* Azure DNS Administration
* Azure Private DNS
* DNS Resolution Validation
* PowerShell Administration
* Cloud Network Troubleshooting

---

## Key Learning Outcomes

* Designed and deployed Azure Virtual Networks.
* Configured multiple subnets for workload segmentation.
* Deployed Azure resources using Infrastructure as Code.
* Configured Public DNS and validated hostname resolution.
* Implemented Azure Private DNS for internal communication.
* Strengthened practical Azure networking administration skills.

---

## Repository Structure

```text
Azure-Virtual-Networking/
│
├── README.md
├── LICENSE
└── images/
    ├── 01-resource-group.png
    ├── 02-virtual-network-created.png
    ├── 03-subnets-configured.png
    ├── 04-arm-template-deployment.png
    ├── 05-public-dns-verification.png
    ├── 06-private-dns-zone.png
    └── 07-private-dns-records.png
```

---

## Author

**Rizwan Saifi**

Aspiring Cloud Infrastructure Engineer

Passionate about Cloud Infrastructure, Azure Administration, Windows Server, Linux, Networking, Automation, and Cloud Operations.
