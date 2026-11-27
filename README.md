# Enterprise Cloud Network Infrastructure – GCP

## Project Overview

Designed and implemented an enterprise-style cloud network infrastructure using **Google Cloud Platform (GCP)**.

The project demonstrates network segmentation, private virtual machine deployment, firewall security, outbound internet connectivity, HTTPS configuration, traffic monitoring, and network troubleshooting.

## Project Objectives

- Build a custom Virtual Private Cloud (VPC).
- Separate departments using dedicated subnets.
- Deploy private Compute Engine virtual machines.
- Configure routing and outbound internet connectivity.
- Implement firewall rules for network access control.
- Monitor network traffic using VPC Flow Logs.
- Configure a secure HTTPS web server.

## Cloud Architecture
![Enterprise Cloud Network Architecture](Enterprise%20Cloud%20Network%20Architecture.png)
**Platform:** Google Cloud Platform  
**Project ID:** `enterprise-cloud-network`  
**Region:** `asia-south1` (Mumbai)

### Network Design

| Component | Configuration |
|---|---|
| VPC | `enterprise-vpc` |
| Sales Subnet | `10.10.10.0/24` |
| HR Subnet | `10.10.20.0/24` |
| Cloud Router | `enterprise-cloud-router` |
| Sales VM | `sales-server-01` |
| HR VM | `hr-server-01` |

### IP Addressing

| Department | VM Name | Internal IP |
|---|---|---|
| Sales | sales-server-01 | `10.10.10.3` |
| HR | hr-server-01 | `10.10.20.2` |

Both virtual machines were deployed using Ubuntu Linux with private internal IP addresses and no external IPv4 addresses.

## Network Configuration

### 1
