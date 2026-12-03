# **Secure VLAN-Based Campus Network** 

## **Project Overview** 

This project demonstrates the design and implementation of a secure, VLAN-based campus network using **Cisco Packet Tracer** . 

The network connects multiple departments through a centralized Layer 3 Core Switch. Each department operates in a separate VLAN to improve network organization, manageability, and security. 

The project also implements inter-VLAN routing, a centralized HTTP server, and Access Control Lists (ACLs) to control communication between departments. 

## **Objectives** 

- Design a structured campus network. 

- Implement IPv4 addressing and subnetting. 

- Configure VLANs for different departments. 

- Enable inter-VLAN routing using a Layer 3 switch. 

- Configure a centralized web server. 

- Implement network security using Extended ACLs. 

- Test network connectivity and security policies. 

## **Network Topology** 

The network consists of: 

- 1 Cisco 2900 Series Router 

- 1 Cisco 3560 Layer 3 Core Switch 

- 5 Cisco 2960 Access Switches 

- End-user PCs 

- 1 Centralized Server 

## **VLAN and IP Addressing** 

### **VLAN ID Department Network Address Default Gateway** 

|10|Administration|192.168.10.0/24|192.168.10.1|
|---|---|---|---|
|20|Computer|192.168.20.0/24|192.168.20.1|
|30|Electronics|192.168.30.0/24|192.168.30.1|
|40|Library|192.168.40.0/24|192.168.40.1|
|50|Server|192.168.50.0/24|192.168.50.1|
|100|Management|192.168.100.0/24|192.168.100.2|



### **Server Configuration:** 

- IP Address: `192.168.50.10` 

- Subnet Mask: `255.255.255.0` 

- Default Gateway: `192.168.50.1` 

- Service: HTTP 

### **Router Configuration:** 

- Interface: `GigabitEthernet0/0` 

- IP Address: `192.168.100.1/24` 

## **Technologies Used** 

- Cisco Packet Tracer 

- IPv4 Addressing 

- VLAN Configuration 

- Layer 3 Switching 

- Inter-VLAN Routing 

- Switched Virtual Interfaces (SVIs) 

- Extended Access Control Lists (ACLs) 

- HTTP Server Configuration 

## **Network Security** 

An Extended ACL is configured on the Core Switch to prevent devices in the Computer Department (VLAN 20) from accessing the Administration Department (VLAN 10). 

### **Security Policy:** 

- Computer VLAN → Administration VLAN: Blocked 

- Computer VLAN → Server VLAN: Allowed 

- Other permitted inter-VLAN traffic: Allowed 

The ACL filters routed traffic entering the Core Switch from VLAN 20. Communication between devices within the same VLAN is not blocked by this inter-VLAN ACL. 

## **Testing and Verification** 

The following tests were performed: 

|**Test**|**Result**|
|---|---|
|Admin PC to Admin Gateway|Successful|
|Admin PC to Server|Successful|
|Computer PC to Admin PC|Blocked by ACL|
|Computer PC to Server|Successful|
|Admin PC accessing HTTP Server|Successful|



Core Switch to Edge Router Successful 

The HTTP server was accessed through: 

```
http://192.168.50.10
```

The default Cisco Packet Tracer welcome page was displayed successfully. 

## **Documentation** 

Additional project documentation: 

- Commands.md – Cisco IOS configuration and verification commands. 

- Troubleshoot.md – Common network issues and troubleshooting procedures. 

## **Conclusion** 

This project demonstrates the practical implementation of a VLAN-based campus network using Cisco Packet Tracer. 

It covers network design, IPv4 addressing, VLAN configuration, inter-VLAN routing, centralized server configuration, and ACL-based network security. 

The implementation provides hands-on experience in network engineering, configuration, troubleshooting, and basic enterprise network security. 

