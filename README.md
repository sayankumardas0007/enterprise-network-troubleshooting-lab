# Enterprise Network Troubleshooting & Failure Simulation Lab

## 📌 Project Overview

This project is a troubleshooting-focused extension of a multi-branch enterprise network topology built using Cisco Packet Tracer.

The objective of this lab is to simulate realistic network failures within an enterprise environment and apply systematic troubleshooting techniques to diagnose and resolve issues.

The topology includes:
- 3 Cisco 2911 Routers (HQ, Branch 1, Branch 2)
- Multiple Cisco 2960 Switches
- VLAN segmentation (HR, Admin, IT)
- OSPF dynamic routing
- Serial WAN connectivity
- DHCP configuration
- ACL-based access control

---

# 🎯 Purpose of This Project

In real-world NOC and enterprise environments, engineers spend more time troubleshooting than configuring.

This lab focuses on:
- Identifying configuration errors
- Verifying network behavior using show commands
- Isolating root causes
- Applying corrective configurations
- Validating restored connectivity

---

# 🧪 Simulated Failure Scenarios

---

## 🔴 Scenario 1: OSPF Neighbor Adjacency Failure

### Problem Observed:
Branch Office 1 was unable to communicate with Branch Office 2.

### Initial Symptoms:
- `show ip ospf neighbor` showed no adjacency
- Routes from Branch 2 missing in routing table

### Root Cause:
Incorrect OSPF network statement (wrong wildcard mask) on Branch 1 router.

### Troubleshooting Steps:

1. Verified OSPF neighbors:

show ip ospf neighbor


2. Checked routing table:

show ip route


3. Reviewed OSPF configuration:

show running-config | section router ospf


4. Identified incorrect network advertisement.

### Resolution:
Corrected the OSPF network statement and re-advertised proper networks.

### Verification:
- OSPF adjacency successfully formed.
- Routes restored in routing table.

---

## 🔴 Scenario 2: VLAN Trunk Misconfiguration

### Problem Observed:
Devices in different VLANs at HQ could not communicate.

### Initial Symptoms:
- PCs received IP addresses via DHCP.
- Inter-VLAN routing failed.

### Root Cause:
Trunk port between switch and router was configured as access mode instead of trunk.

### Troubleshooting Steps:

1. Checked VLAN configuration:

show vlan brief


2. Verified trunk status:

show interfaces trunk


3. Identified missing trunk configuration.

### Resolution:
Reconfigured interface to trunk mode:

interface g0/1
switchport mode trunk


### Verification:
Inter-VLAN communication restored successfully.

---

## 🔴 Scenario 3: Extended ACL Blocking Excess Traffic

### Problem Observed:
Admin VLAN could not access other VLANs unexpectedly.

### Root Cause:
Incorrect ACL entry blocking entire subnet instead of specific HR-to-IT restriction.

### Troubleshooting Steps:

1. Verified ACL configuration:

show access-lists


2. Reviewed interface ACL application:

show running-config interface g0/0.10


3. Identified overly restrictive deny statement.

### Resolution:
Modified ACL to only block HR VLAN from accessing IT VLAN.

Example corrected ACL:

access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 100 permit ip any any


### Verification:
- HR restricted from IT.
- All other communication functional.

---

## 🔴 Scenario 4: Serial WAN Link Down

### Problem Observed:
Branch 2 unreachable from HQ.

### Initial Symptoms:
Serial interface showed `up/down`.

### Root Cause:
Clock rate was not configured on DCE side.

### Troubleshooting Steps:

1. Checked interface status:

show ip interface brief


2. Verified DCE side:

show controllers serial 0/3/0


3. Identified missing clock rate.

### Resolution:
Configured clock rate on DCE interface:

interface serial 0/0/0
clock rate 64000
no shutdown



### Verification:
Interface changed to `up/up` and connectivity restored.

---

# 🧠 Troubleshooting Methodology Used

For each failure:

1. Identify symptoms
2. Verify connectivity
3. Check routing table
4. Check protocol status
5. Inspect configuration
6. Apply correction
7. Re-test and validate

---

# 📡 Key Commands Used

- `show ip route`
- `show ip ospf neighbor`
- `show ip interface brief`
- `show access-lists`
- `show vlan brief`
- `show interfaces trunk`
- `show controllers serial`

---

# 🎓 Learning Outcomes

This project strengthened:

- OSPF troubleshooting skills
- VLAN and trunk verification techniques
- ACL debugging
- WAN serial diagnostics
- Structured fault isolation
- Logical problem-solving approach

---

# 🛠 Tools Used

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960 Switches

---

# 🚀 Conclusion

This troubleshooting lab demonstrates practical problem-solving ability within an enterprise network environment. It reflects operational-level thinking required for NOC and network engineering roles.

