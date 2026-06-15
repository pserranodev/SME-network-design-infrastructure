Description
This project is a virtualized network environment designed for experimenting with traffic segmentation and network automation. Using GNS3, this lab orchestrates Cisco networking hardware and containerized environments to enable the implementation of multi-VLAN architectures and programmatic network management.

Infrastructure
The lab is deployed on a GNS3 VM and consists of the following components:

Access Layer: A Cisco IOSvL2 switch configured with multiple VLANs (Tech, Ops, Finance) to enforce traffic segmentation.

Service Layer: Docker containers and lightweight virtual machines (VPCS) serving as user endpoints.

Automation: Python-based nodes integrated into the topology, designed to execute configuration and remote management scripts.

Connectivity: A central Gateway node providing inter-VLAN routing and external network access.

Objectives
Network Segmentation: Implement and isolate traffic using VLANs to apply Layer 2 security principles.

Programmable Automation: Use the Paramiko Python library to automate switch configuration (e.g., creating VLANs, assigning ports, and managing credentials).

Remote Management: Establish a secure management infrastructure using SSH.

Environment Validation: Verify connectivity and deploy network policies in a controlled, replicable environment.
