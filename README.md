# Multi-AS BGP Routing Project | RIP, OSPF & EIGRP Integration

<img src="BGP Assingmrnt.png"
     alt="Multi-AS-BGP-Routing-Project-RIP-OSPF-EIGRP-Integration"
     width="100%"/>

## 📌 Project Overview

This project demonstrates the integration of three Autonomous Systems (AS 100, AS 200, and AS 300), each running a different Interior Gateway Protocol (IGP).

The main objective was to establish end-to-end connectivity between multiple routing domains using **BGP (Border Gateway Protocol)**, including eBGP and iBGP peering, OSPF-to-BGP route redistribution, next-hop manipulation, and default routing.

The network was designed and implemented in **GNS3** using Cisco routers.

---

## 🏗️ Network Topology

![Multi-AS BGP Network Topology](Topology/BGP-Topology.png)

The topology consists of three Autonomous Systems:

| Autonomous System | IGP | Routers |
|---|---|---|
| AS 100 | RIP | R6, R7 |
| AS 200 | OSPF | R1, R2, R3, R4 |
| AS 300 | EIGRP | R5, R8, R9 |

---

## ⚙️ Network Implementation

### 1. AS 100 – RIP & BGP

**Routers:** R6 and R7

- Configured RIP Version 2 between R6 and R7.
- Disabled automatic route summarization using `no auto-summary`.
- Established an iBGP session between R6 and R7 within AS 100.
- Configured `next-hop-self` on the iBGP peering.
- Established an eBGP session between R6 (AS 100) and R1 (AS 200).

**RIP Configuration:**

```cisco
router rip
 version 2
 network 10.0.0.0
 no auto-summary
```

On R7, the additional RIP network statement was configured:

```cisco
router rip
 network 172.16.0.0
```

**BGP Configuration – R6:**

```cisco
router bgp 100
 network 10.1.25.0 mask 255.255.255.0
 network 172.16.1.0 mask 255.255.255.0
 network 172.16.2.0 mask 255.255.255.0
 network 172.16.3.0 mask 255.255.255.0

 neighbor 10.1.25.2 remote-as 100
 neighbor 10.1.25.2 next-hop-self

 neighbor 30.0.0.2 remote-as 200
```

**BGP Configuration – R7:**

```cisco
router bgp 100
 network 172.16.1.0 mask 255.255.255.0
 network 172.16.2.0 mask 255.255.255.0
 network 172.16.3.0 mask 255.255.255.0

 neighbor 10.1.25.1 remote-as 100
 neighbor 10.1.25.1 next-hop-self
```

### 2. AS 200 – OSPF & BGP

**Routers:** R1, R2, R3, and R4

- Configured OSPF Process 1 across the four routers.
- Used OSPF Area 0 for the internal routing domain.
- Established three iBGP sessions within AS 200.
- Configured `next-hop-self` on selected iBGP neighbor relationships.
- Established eBGP connectivity with AS 100 and AS 300.
- Redistributed OSPF routes into BGP on R1.
- Configured OSPF default route advertisement on R1 and R4.

#### OSPF Configuration

OSPF Process 1 was configured with the following router IDs:

| Router | OSPF Router ID |
|---|---|
| R1 | 1.1.1.1 |
| R2 | 2.2.2.2 |
| R3 | 3.3.3.3 |
| R4 | 4.4.4.4 |

R1 and R2 have the following OSPF interface configuration:

```cisco
interface Serial1/0
 ip ospf 1 area 0

interface Serial1/1
 ip ospf 1 area 0
```

#### iBGP Peering – AS 200

Three iBGP sessions were established:

| BGP Peers | Relationship |
|---|---|
| R1 ↔ R3 | iBGP |
| R1 ↔ R4 | iBGP |
| R3 ↔ R4 | iBGP |

**Important:** R2 participates in OSPF but does not have a BGP configuration or iBGP peering.

#### BGP Configuration – R1

```cisco
router bgp 200
 bgp log-neighbor-changes

 network 10.1.12.0 mask 255.255.255.0
 network 10.1.13.0 mask 255.255.255.0
 network 10.1.24.0 mask 255.255.255.0
 network 10.1.34.0 mask 255.255.255.0
 network 30.0.0.0 mask 255.255.255.0

 redistribute ospf 1

 neighbor 10.1.13.2 remote-as 200
 neighbor 10.1.13.2 next-hop-self

 neighbor 10.1.34.2 remote-as 200
 neighbor 10.1.34.2 next-hop-self

 neighbor 30.0.0.1 remote-as 100
```

#### BGP Configuration – R3

```cisco
router bgp 200
 bgp log-neighbor-changes

 neighbor 10.1.13.1 remote-as 200
 neighbor 10.1.13.1 next-hop-self

 neighbor 10.1.34.2 remote-as 200
```

#### BGP Configuration – R4

```cisco
router bgp 200
 bgp log-neighbor-changes

 network 10.1.12.0 mask 255.255.255.0
 network 10.1.13.0 mask 255.255.255.0
 network 10.1.24.0 mask 255.255.255.0
 network 10.1.34.0 mask 255.255.255.0
 network 20.0.0.0 mask 255.255.255.0

 neighbor 10.1.13.1 remote-as 200
 neighbor 10.1.13.1 next-hop-self

 neighbor 10.1.34.1 remote-as 200

 neighbor 20.0.0.2 remote-as 300
```

#### OSPF-to-BGP Route Redistribution

Configured on R1 to redistribute OSPF routes into BGP AS 200:

```cisco
router bgp 200
 redistribute ospf 1
```

This allows eligible OSPF routes to be injected into BGP and advertised to BGP neighbors, subject to BGP policies and route selection.

#### OSPF Default Route Advertisement

Configured on R1 and R4:

```cisco
router ospf 1
 default-information originate
```

This command advertises a default route into OSPF when the router has a default route in its routing table.

### 3. AS 300 – EIGRP & BGP

**Routers:** R5, R8, and R9

- Configured EIGRP AS 1 across R5, R8, and R9.
- Advertised the internal EIGRP networks.
- Established an eBGP session between R5 (AS 300) and R4 (AS 200).
- Configured static default routes on R8 and R9.

#### EIGRP Configuration – R5

```cisco
router eigrp 1
 network 50.1.0.0 0.0.255.255
 network 60.0.0.1 0.0.0.0
 network 70.0.0.2 0.0.0.0
```

#### BGP Configuration – R5

```cisco
router bgp 300
 bgp log-neighbor-changes

 network 50.1.1.0 mask 255.255.255.0
 network 50.1.2.0 mask 255.255.255.0
 network 50.1.3.0 mask 255.255.255.0
 network 60.0.0.0 mask 255.255.255.0
 network 70.0.0.0 mask 255.255.255.0
 network 80.0.0.0 mask 255.255.255.0

 neighbor 20.0.0.1 remote-as 200
```

#### EIGRP Configuration – R8

```cisco
router eigrp 1
 network 60.0.0.2 0.0.0.0
 network 80.0.0.1 0.0.0.0
```

**Static Default Route – R8:**

```cisco
ip route 0.0.0.0 0.0.0.0 60.0.0.1
```

#### EIGRP Configuration – R9

```cisco
router eigrp 1
 network 70.0.0.1 0.0.0.0
 network 80.0.0.2 0.0.0.0
```

**Static Default Route – R9:**

```cisco
ip route 0.0.0.0 0.0.0.0 70.0.0.2
```

---

## 🔄 BGP Architecture

The project uses eBGP and iBGP to exchange routing information across and within Autonomous Systems.

### External BGP (eBGP)

eBGP sessions connect different Autonomous Systems:

| Local Router | Remote Router | Local AS | Remote AS |
|---|---|---|---|
| R6 | R1 | 100 | 200 |
| R4 | R5 | 200 | 300 |

### Internal BGP (iBGP)

iBGP sessions exchange BGP routes within the same AS:

**AS 100:**
- R6 ↔ R7

**AS 200:**
- R1 ↔ R3
- R1 ↔ R4
- R3 ↔ R4

### BGP Next-Hop-Self

The `next-hop-self` command was configured on selected iBGP neighbor relationships to make the advertising router the next hop for routes advertised to its peer.

This helps ensure that BGP next-hop addresses are reachable through the internal routing domain.

---

## 🧪 Verification & Testing

After completing the configurations, routing operation and end-to-end connectivity were tested.

**Verification objectives:**

- Verify RIP Version 2 operation.
- Verify OSPF neighbor relationships and route exchange.
- Verify EIGRP adjacency and routing.
- Verify eBGP and iBGP neighbor relationships.
- Verify BGP route advertisement between Autonomous Systems.
- Verify OSPF-to-BGP route redistribution.
- Verify BGP next-hop behavior.
- Verify OSPF default route advertisement.
- Verify static default routes on R8 and R9.
- Perform end-to-end ICMP connectivity tests.

**Final Result:** All network destinations were successfully reachable through end-to-end ping testing.

---

## 🛠️ Technologies & Protocols

- Cisco IOS
- GNS3
- Border Gateway Protocol (BGP)
- External BGP (eBGP)
- Internal BGP (iBGP)
- Routing Information Protocol (RIP v2)
- Open Shortest Path First (OSPF)
- Enhanced Interior Gateway Routing Protocol (EIGRP)
- OSPF-to-BGP Route Redistribution
- BGP Next-Hop-Self
- Static Routing
- Default Route Advertisement
- ICMP Connectivity Testing

---

## 🎯 Key Learning Outcomes

This project strengthened my practical understanding of:

- BGP operation across multiple Autonomous Systems.
- The differences between eBGP and iBGP.
- Establishing and troubleshooting BGP peer relationships.
- BGP next-hop attribute behavior.
- Redistributing OSPF routes into BGP.
- Integrating multiple IGP routing domains.
- Default route advertisement and static routing.
- End-to-end connectivity troubleshooting in a multi-AS environment.

---

## 👨‍💻 Author

**Ahmed Nawar**

Networking | NOC | Network Automation

- **GitHub:** [AhmedNawar2003](https://github.com/AhmedNawar2003)
- **LinkedIn:** [Ahmed Nawar](https://www.linkedin.com/in/ahmed-nawar-246513243)
