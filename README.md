# Lab – Troubleshooting VLAN Configurations

## Objectives
- Part 1: Build the Network and Configure Basic Device Settings  
- Part 2: Troubleshoot VLAN 10  
- Part 3: Troubleshoot VLAN 20  

---

## Addressing Table
| Device | Interface | IP Address     | Subnet Mask     | Default Gateway |
|--------|-----------|----------------|-----------------|-----------------|
| S1     | VLAN 1    | 192.168.1.2    | 255.255.255.0   | N/A             |
| S2     | VLAN 1    | 192.168.1.3    | 255.255.255.0   | N/A             |
| PC-A   | NIC       | 192.168.10.2   | 255.255.255.0   | 192.168.10.1    |
| PC-B   | NIC       | 192.168.10.3   | 255.255.255.0   | 192.168.10.1    |
| PC-C   | NIC       | 192.168.20.3   | 255.255.255.0   | 192.168.20.1    |

---

## Switch Port Assignment Specifications
| Ports     | Assignment         | Network           |
|-----------|--------------------|-------------------|
| F0/1      | 802.1Q Trunk       | N/A               |
| F0/6–12   | VLAN 10 – Students | 192.168.10.0/24   |
| F0/13–18  | VLAN 20 – Faculty  | 192.168.20.0/24   |
| F0/19–24  | VLAN 30 – Guest    | 192.168.30.0/24   |

---

## Background
VLANs provide logical segmentation within an internetwork and improve network performance by separating large broadcast domains into smaller ones. In this lab, a school is implementing VLANs to separate traffic from students, faculty, and guests. Errors in the VLAN and trunking configurations must be identified and corrected.  

---

## Instructions

### Part 1: Build the Network and Configure Basic Device Settings
1. Cable the network as shown in the topology.  
2. Configure PC hosts.  
3. Initialize and reload the switches.  
4. Configure basic settings:  
   - Disable DNS lookup  
   - Configure IP addresses (see table)  
   - Console/VTY password: `cisco`  
   - Privileged EXEC password: `class`  

### Part 2: Troubleshoot VLAN 10
- Verify VLAN configuration on S1 and S2 with `show vlan brief`.  
- Verify trunk configuration with `show interfaces trunk`.  
- Correct errors on F0/1 and VLAN 10 until PC-A can ping PC-B.  

### Part 3: Troubleshoot VLAN 20
- Reassign PC-A to VLAN 20 (192.168.20.2/24, GW 192.168.20.1).  
- Assign the port for PC-A to VLAN 20.  
- Verify and correct VLAN 20 configuration on S1 and S2 until PC-A can ping PC-C.  

---

## Reflection
1. Why is a correctly configured trunk port critical in a multi-VLAN environment?  
2. Why would a network administrator limit traffic for specific VLANs on a trunk port?  
