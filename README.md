# Design a Secure Environment Using Azure Bastion and Network Security Groups

This README details the steps for creating a secure test environment in Azure using Bastion and Network Security Groups (NSGs).

## Objectives
- Host Web and DB VMs on Azure (Windows Server 2019)
- Use a single Virtual Network
- Secure access via Azure Bastion
- Restrict traffic using NSGs

## Architecture Overview
- Internet -> Web VM (HTTPS only)
- Web VM -> DB VM (SQL/Private)
- Bastion Host -> Web/DB VMs (RDP)
- NSGs restrict all other inbound connections

## Key Steps
1. Create Resource Group & VNet with three subnets: web, db, and AzureBastionSubnet.
2. Deploy two Windows Server 2019 VMs (web and db).
3. Create NSGs for each subnet to restrict inbound traffic.
4. Deploy Bastion Host for secure RDP access.
5. Validate connectivity.
6. Clean up resources.

## Clean-up Command
```bash
az group delete --name rg-test-bastion --yes --no-wait
```
