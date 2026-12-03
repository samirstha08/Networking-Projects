# **Network Configuration Commands** 

This document contains the Cisco IOS commands used to configure and verify the Secure VLAN-Based Campus Network in Cisco Packet Tracer. 

## **1. Basic Device Configuration** 

Enter privileged EXEC mode and global configuration mode. 

```
enable
configure terminal
hostname CORE_SWITCH
```

Change the hostname according to the device being configured. 

## **2. VLAN Creation** 

Create the six VLANs on the Core Switch. 

```
vlan 10
 name ADMIN
exit
```

```
vlan 20
 name COMPUTER
exit
```

```
vlan 30
 name ELECTRONICS
exit
```

```
vlan 40
 name LIBRARY
exit
```

```
vlan 50
 name SERVER
exit
```

```
vlan 100
 name MANAGEMENT
exit
```

## **3. Core Switch Port Configuration** 

Assign the connected departmental access switches to their respective VLANs. 

### **Administration – VLAN 10** 

```
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 10
 no shutdown
```

```
exit
```

### **Computer – VLAN 20** 

```
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 20
 no shutdown
exit
```

### **Electronics – VLAN 30** 

```
interface fastEthernet 0/4
 switchport mode access
 switchport access vlan 30
 no shutdown
exit
```

### **Library – VLAN 40** 

```
interface fastEthernet 0/5
 switchport mode access
 switchport access vlan 40
 no shutdown
exit
```

### **Server – VLAN 50** 

```
interface fastEthernet 0/6
 switchport mode access
 switchport access vlan 50
 no shutdown
exit
```

### **Router Connection – VLAN 100** 

```
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 100
 no shutdown
exit
```

**Note:** These are the port assignments used in the implemented topology. Departmental uplinks are configured as access ports rather than trunk ports. 

## **4. Access Switch VLAN Configuration** 

Create the required VLAN on each departmental access switch. 

Example for the Administration switch: 

```
enable
configure terminal
```

```
vlan 10
 name ADMIN
exit
```

Configure its uplink and connected PC ports as access ports in VLAN 10. 

```
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
```

Apply equivalent configurations to other departmental switches using their respective VLAN IDs. 

**Switch VLAN ID** Admin Switch 10 Computer Switch 20 Electronics Switch 30 Library Switch 40 Server Switch 50 

## **5. Core Switch SVI Configuration** 

Configure the Switched Virtual Interfaces (SVIs) to provide default gateways for each VLAN. 

### **Administration – VLAN 10** 

```
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
```

### **Computer – VLAN 20** 

```
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
```

### **Electronics – VLAN 30** 

```
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
```

### **Library – VLAN 40** 

```
interface vlan 40
 ip address 192.168.40.1 255.255.255.0
```

```
 no shutdown
exit
```

### **Server – VLAN 50** 

```
interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
exit
```

### **Management – VLAN 100** 

```
interface vlan 100
 ip address 192.168.100.2 255.255.255.0
 no shutdown
exit
```

## **6. Enable Inter-VLAN Routing** 

Enable Layer 3 routing on the Cisco 3560 Core Switch. 

```
ip routing
```

This allows communication between different VLANs according to the configured routing and security policies. 

## **7. Edge Router Configuration** 

Configure the router interface connected to the Core Switch. 

```
enable
configure terminal
```

```
interface gigabitEthernet 0/0
 ip address 192.168.100.1 255.255.255.0
 no shutdown
exit
```

### **Router and Core Switch Addressing** 

**Device Interface IP Address** Edge Router G0/0 192.168.100.1 Core Switch VLAN 100 192.168.100.2 

## **8. End Device IP Configuration** 

Configure PCs manually through: 

**PC → Desktop → IP Configuration** 

### **Administration PCs** 

**Device IP Address Default Gateway** Admin PC 1 192.168.10.2 192.168.10.1 Admin PC 2 192.168.10.3 192.168.10.1 Admin PC 3 192.168.10.4 192.168.10.1 

### **Computer PCs** 

**Device IP Address Default Gateway** Computer PC 1 192.168.20.2 192.168.20.1 Computer PC 2 192.168.20.3 192.168.20.1 Computer PC 3 192.168.20.4 192.168.20.1 

Subnet mask for all listed PCs: 

```
255.255.255.0
```

Electronics and Library PCs should use IP addresses from their respective VLAN subnets and the corresponding SVI as their default gateway. 

## **9. Server Configuration** 

Configure the centralized server through: 

**Server → Desktop → IP Configuration** 

|**Parameter**|**Value**|
|---|---|
|IP Address|192.168.50.10|
|Subnet Mask|255.255.255.0|
|Default Gateway|192.168.50.1|



### **Enable HTTP Service** 

Navigate to: 

**Server → Services → HTTP → ON** 

Access the server from a PC browser: 

```
http://192.168.50.10
```

## **10. Extended ACL Configuration** 

Configure ACL 100 to block communication from the Computer Department (VLAN 20) to the Administration Department (VLAN 10). 

```
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip any any
```

### **Apply ACL to VLAN 20** 

```
interface vlan 20
 ip access-group 100 in
exit
```

### **ACL Explanation** 

**ACL Rule** 

#### **Purpose** 

Deny 192.168.20.0/24 to 192.168.10.0/24 Blocks Computer-to-Admin routed traffic Permit IP any any Allows other IP traffic 

The ACL filters routed traffic entering the Core Switch from VLAN 20. It does not filter communication between devices within the same VLAN. 

## **11. Network Verification Commands** 

### **Check VLANs** 

```
show vlan brief
```

### **Check Interface Status** 

```
show ip interface brief
```

### **Check Routing Table** 

```
show ip route
```

### **Check ACL Configuration** 

```
show access-lists
```

### **Check ACL Application** 

```
show ip interface vlan 20
```

### **Check Connected Devices** 

```
show cdp neighbors
```

### **Check Running Configuration** 

```
show running-config
```

## **12. Connectivity Testing** 

Use the following commands from PCs to test network connectivity. 

### **Test Default Gateway** 

From an Administration PC: 

```
ping 192.168.10.1
```

From a Computer PC: 

```
ping 192.168.20.1
```

### **Test Server Connectivity** 

```
ping 192.168.50.10
```

### **Test Router Connectivity** 

From the Core Switch: 

```
ping 192.168.100.1
```

### **Test ACL Security** 

From a Computer PC, attempt to reach an Administration PC: 

```
ping 192.168.10.2
```

Expected result: Communication should be blocked by ACL 100. 

From the same Computer PC, test the server: 

```
ping 192.168.50.10
```

Expected result: Communication should succeed. 

## **13. Save Device Configuration** 

Save the running configuration to startup configuration on each router and switch. 

```
copy running-config startup-config
```

Alternatively: 

```
write
```

This ensures that configurations are retained when devices are restarted. 

## **Important Notes** 

- These commands document the main configuration used in this project. 

- Interface numbers must match the actual Packet Tracer topology. 

- Configure VLANs on the appropriate access switches. 

- Ensure the SVIs are operational before testing inter-VLAN communication. 

- Verify that ACL 100 is applied inbound on VLAN 20. 

- DHCP, DNS, NAT, SSH, and port security are not included as completed configurations in this project. 

**Project:** Secure VLAN-Based Campus Network **Simulation Tool:** Cisco Packet Tracer 

