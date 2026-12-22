# Enterprise STP & RSTP Failover Lab

## Project Overview

This project demonstrates Layer 2 network redundancy, loop prevention, path cost manipulation, and network recovery using Spanning Tree Protocol (STP) and Rapid Spanning Tree Protocol (RSTP) in Cisco Packet Tracer.

The lab was completed as part of my CCNA preparation and practical network engineering portfolio.

## Network Topology

![Network Topology](Screenshots/01_Network_Topology.jpg)

- 3 Cisco switches
- 2 end devices
- Redundant Gigabit Ethernet links
- VLAN 1
- Network: 192.168.10.0/24

## Lab Objectives

- Configure and verify PVST+ and Rapid PVST+.
- Control root bridge election using bridge priority.
- Identify root, designated, and alternate ports.
- Manipulate STP interface costs.
- Simulate a network link failure.
- Verify network reconvergence and connectivity recovery.
- Restore the original network topology.

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.20 | 255.255.255.0 |

## Root Bridge Election

Switch0 was configured with a bridge priority of 24576, making it the preferred root bridge for VLAN 1.

The effective bridge priority was 24577 because of the extended system ID.

```cisco
spanning-tree vlan 1 priority 24576
```

![PVST Root Bridge](Screenshots/02_PVST_Root_Bridge.jpg)

## Rapid PVST+ Configuration

Rapid PVST+ was enabled on all three switches.

```cisco
spanning-tree mode rapid-pvst
show spanning-tree vlan 1
```

![RSTP Root Bridge](Screenshots/03_RSTP_Root_Bridge.jpg)

## STP Path Cost Manipulation

The cost of GigabitEthernet0/2 on Switch2 was manually increased to 20.

```cisco
interface gigabitEthernet0/2
 spanning-tree vlan 1 cost 20
```

Switch2 preferred the indirect path through Switch1 because its cumulative root path cost was 8 instead of 20.

| Switch | Root Port | Root Path Cost |
|---|---|---:|
| Switch0 | None (Root Bridge) | 0 |
| Switch1 | Gi0/2 | 4 |
| Switch2 | Gi0/1 | 8 |

Switch2 Gi0/2 operated as an alternate port in the discarding state.

![Switch1 RSTP](Screenshots/04_RSTP_Switch1.jpg)

![Switch2 RSTP](Screenshots/05_RSTP_Switch2.jpg)

## Baseline Connectivity

ICMP connectivity was verified between PC0 and PC1 before introducing a network failure.

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

![Baseline Connectivity](Screenshots/06_Baseline_Connectivity.jpg)

## Link Failure Simulation

The preferred link between Switch1 and Switch0 was administratively disabled.

On Switch1:

```cisco
interface gigabitEthernet0/2
 shutdown
```

![Link Failure](Screenshots/07_Link_Failure.jpg)

RSTP recalculated the network topology and established a new loop-free forwarding path.

| Switch | New Root Port | Root Path Cost |
|---|---|---:|
| Switch1 | Gi0/1 | 24 |
| Switch2 | Gi0/2 | 20 |

The alternative forwarding path became:

PC0 - Switch1 - Switch2 - Switch0 - PC1

![Switch1 Failover](Screenshots/08_Switch1_Failover.jpg)

![Switch2 Failover](Screenshots/09_Switch2_Failover.jpg)

## Connectivity Recovery

The initial ping test experienced two timeouts during network recovery.

A subsequent ping test achieved 100% success, demonstrating restored connectivity through the redundant path.

![Connectivity Recovery](Screenshots/10_Connectivity_Recovery.jpg)

## Link Restoration

The original connection was restored using:

```cisco
interface gigabitEthernet0/2
 no shutdown
```

RSTP returned to the preferred spanning-tree topology. Switch1 returned to a root path cost of 4, and Switch2 returned to a root path cost of 8.

![Switch1 Restoration](Screenshots/11_Switch1_Restoration.jpg)

![Switch2 Restoration](Screenshots/12_Switch2_Restoration.jpg)

## Test Results

| Test | Result |
|---|---|
| Root bridge election | Successful |
| Rapid PVST+ configuration | Successful |
| Path cost manipulation | Successful |
| Baseline ICMP connectivity | Successful |
| Redundant path activation | Successful |
| Connectivity recovery | Successful |
| Original STP topology restoration | Successful |

## Skills Demonstrated

- Cisco IOS configuration
- Layer 2 switching
- STP and RSTP
- Root bridge election
- Bridge priority and path cost manipulation
- Network redundancy
- Network failure simulation
- Network troubleshooting
- ICMP connectivity verification
- Technical documentation

## Tools Used

- Cisco Packet Tracer 8.2.2
- Cisco IOS
- GitHub

## Author

Dean Otuya

Cybersecurity and Computer Network Engineering

CCNA preparation | Network Engineering | Cloud Security
