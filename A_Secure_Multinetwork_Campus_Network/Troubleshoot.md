# **Network Troubleshooting** 

## **Overview** 

This document describes common network issues encountered during the implementation of the Secure VLAN-Based Campus Network using Cisco Packet Tracer. 

It includes troubleshooting procedures, verification commands, possible causes, and solutions for VLAN configuration, IP addressing, inter-VLAN routing, server connectivity, and network security. 

## **1. VLAN Connectivity Issues** 

**Problem:** Devices cannot communicate within their expected departmental network. 

### **Possible Causes:** 

- VLAN has not been created. 

- Switch port is assigned to the wrong VLAN. 

- Incorrect access port configuration. 

- Physical connection is down. 

### **Verification Commands:** 

```
show vlan brief
show interfaces status
```

### **Solution:** 

Verify that the required VLAN exists. 

Example for Administration: 

```
configure terminal
```

```
vlan 10
 name ADMIN
exit
```

```
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
```

Repeat the appropriate VLAN configuration on the relevant switches. 

## **2. Default Gateway Not Reachable** 

**Problem:** A PC cannot ping its default gateway. 

### **Possible Causes:** 

- Incorrect IP address. 

- Incorrect subnet mask. 

- Incorrect default gateway. 

- PC connected to the wrong VLAN. 

- SVI interface is down. 

### **Verification:** 

Check the PC configuration: 

### **PC → Desktop → IP Configuration** 

Example Administration PC: 

**Parameter Configuration** IP Address 192.168.10.2 Subnet Mask 255.255.255.0 Default Gateway 192.168.10.1 

Test connectivity: 

```
ping 192.168.10.1
```

### **Solution:** 

Correct the IP configuration and verify that the corresponding VLAN and SVI are operational. 

## **3. SVI Interface Down** 

**Problem:** A VLAN interface shows a down status. 

### **Possible Causes:** 

- VLAN does not exist. 

- No active Layer 2 port is associated with the VLAN. 

- SVI is administratively shut down. 

- Connected switch port or link is down. 

### **Verification Command:** 

```
show ip interface brief
```

### **Solution:** 

Verify that the VLAN exists and has an active associated port. 

Enable the SVI: 

```
configure terminal
interface vlan 10
 no shutdown
exit
```

Check the interface status again: 

```
show ip interface brief
```

Expected status for an operational SVI: 

```
up/up
```

## **4. Inter-VLAN Communication Failure** 

**Problem:** Devices in different VLANs cannot communicate. 

### **Possible Causes:** 

- IP routing is disabled. 

- Incorrect SVI IP addresses. 

- Incorrect PC default gateways. 

- VLAN interfaces are down. 

- An ACL is blocking the traffic. 

### **Verification Commands:** 

```
show ip interface brief
show ip route
```

### **Solution:** 

Enable Layer 3 routing on the Core Switch: 

```
configure terminal
ip routing
```

Verify that each VLAN has the correct gateway and that the required SVIs are operational. 

## **5. ACL Blocking Unexpected Traffic** 

**Problem:** Devices cannot communicate with other departments or servers. 

### **Possible Causes:** 

- Incorrect ACL rule. 

- ACL applied to the wrong interface. 

- ACL applied in the wrong direction. 

###  Missing permit statement. 

### **Verification Commands:** 

```
show access-lists
show ip interface vlan 20
```

### **Expected ACL Configuration:** 

```
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip any any
```

### **Expected ACL Application:** 

```
interface vlan 20
 ip access-group 100 in
```

### **Solution:** 

Verify that ACL 100 is applied inbound on VLAN 20. 

The expected security behavior is: 

**Source Destination Expected Result** Computer VLAN Administration VLAN Blocked Computer VLAN Server VLAN Allowed 

Computer VLAN Other permitted VLANs Allowed 

**Important:** This ACL filters routed traffic from VLAN 20. Devices communicating within the same VLAN use Layer 2 switching and are not blocked by this SVI ACL. 

## **6. Server Connectivity Failure** 

**Problem:** Users cannot access the centralized server. 

### **Possible Causes:** 

- Incorrect server IP address. 

- Incorrect subnet mask. 

- Incorrect default gateway. 

- Server connected to the wrong VLAN. 

- HTTP service is disabled. 

### **Verification:** 

Check the server configuration: 

**Server → Desktop → IP Configuration** 

Expected configuration: 

**Parameter Value** IP Address 192.168.50.10 Subnet Mask 255.255.255.0 Default Gateway 192.168.50.1 

Test server connectivity: 

```
ping 192.168.50.10
```

### **Solution:** 

1. Correct the server IP configuration. 

2. Verify that the server belongs to VLAN 50. 

3. Verify that the VLAN 50 SVI is operational. 

4. Navigate to Server → Services → HTTP. 

5. Ensure HTTP is switched ON. 

Access the server through: 

```
http://192.168.50.10
```

## **7. Router and Core Switch Connectivity Failure** 

**Problem:** The Edge Router and Core Switch cannot communicate. 

### **Possible Causes:** 

- Incorrect IP addresses. 

- Router interface is shut down. 

- Core switch port assigned to the wrong VLAN. 

- Physical connection problem. 

### **Expected IP Configuration:** 

**Device Interface IP Address** Edge Router G0/0 192.168.100.1 Core Switch VLAN 100 192.168.100.2 

### **Verification Commands:** 

```
show ip interface brief
show vlan brief
show cdp neighbors
```

### **Solution:** 

Router configuration: 

```
configure terminal
```

```
interface gigabitEthernet 0/0
 ip address 192.168.100.1 255.255.255.0
 no shutdown
exit
```

Core Switch port configuration: 

```
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 100
 no shutdown
exit
```

Test connectivity from the Core Switch: 

```
ping 192.168.100.1
```

## **8. Physical Connectivity Problems** 

**Problem:** Devices cannot establish a network connection despite correct IP and VLAN configurations. 

### **Possible Causes:** 

- Incorrect cable type. 

- Cable connected to the wrong interface. 

- Device interface is disabled. 

- Link is physically disconnected. 

### **Verification Commands:** 

```
show interfaces status
show ip interface brief
show cdp neighbors
```

### **Solution:** 

1. Check the physical connections in Packet Tracer. 2. Verify the correct interface connections. 

3. Ensure interfaces are enabled using `no shutdown` . 

4. Wait for the link indicators to become operational. 

## **9. Useful Troubleshooting Commands** 

The following commands help identify network configuration and connectivity problems. 

**Command Purpose** `show vlan brief` Displays VLANs and port assignments `show ip interface brief` Displays interface IP addresses and status `show ip route` Displays the routing table `show access-lists` Displays configured ACL rules 

`show ip interface vlan 20` Checks ACL application on VLAN 20 

`show cdp neighbors` Displays directly connected Cisco devices `show interfaces status` Displays switch port status `show running-config` Displays the active configuration `ping <IP>` Tests network connectivity `traceroute <IP>` Identifies the routed path to a destination 

## **10. Troubleshooting Methodology** 

A systematic troubleshooting process helps identify and resolve network issues efficiently. 

1. **Physical Layer:** Check cables, ports, and link status. 

2. **IP Configuration:** Verify IP addresses, subnet masks, and default gateways. 

3. **VLAN Configuration:** Confirm VLAN creation and port assignments. 

4. **SVI Status:** Verify that the required VLAN interfaces are operational. 

5. **Routing:** Check whether inter-VLAN routing is enabled. 

6. **Security:** Inspect ACL rules and their interface application. 

7. **Connectivity:** Perform ping tests to verify communication. 

8. **Server Services:** Verify server addressing and HTTP service status. 

## **11. Project-Specific Troubleshooting Results** 

During implementation, the following issues and behaviors were investigated and tested: 

|**Issue / Test**|**Resolution or Result**|
|---|---|
|VLAN connectivity|VLANs and access-port assignments configured|
|VLAN 100 initially down|VLAN interface became operational|
|Router connectivity|Core Switch successfully pinged 192.168.100.1|
|Inter-VLAN routing|Enabled using`ip routing`|
|Computer-to-Admin communication|Blocked using Extended ACL 100|
|Computer-to-Server communication|Successful|
|HTTP server access|Cisco Packet Tracer welcome page displayed|



## **12. Conclusion** 

Troubleshooting is an essential part of network implementation and maintenance. 

This project provided practical experience in identifying and resolving issues related to VLAN configuration, IP addressing, Layer 3 switching, inter-VLAN routing, server connectivity, and ACL-based security. 

The troubleshooting procedures documented here can also be used as a reference for maintaining and expanding the campus network. 

**Project:** Secure VLAN-Based Campus Network **Simulation Tool:** Cisco Packet Tracer **Documentation:** Network Troubleshooting Guide 

