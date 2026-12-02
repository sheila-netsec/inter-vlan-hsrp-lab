# Inter-VLAN Routing and HSRP First-Hop Redundancy (Cisco Packet Tracer)

Three labs built in Cisco Packet Tracer, using the same three VLANs throughout:

| VLAN | Name  | Subnet           | Gateway |
|------|-------|------------------|---------|
| 10   | Sales | 192.168.10.0/24  | .1      |
| 20   | HR    | 192.168.20.0/24  | .1      |
| 30   | IT    | 192.168.30.0/24  | .1      |

Full write-up with all screenshots: [report.pdf](report.pdf)

## Labs

### Part A - Router-on-a-stick
SW1 (2960) trunks to R1 (2911). R1 has one dot1Q subinterface per VLAN.
Configs: [`partA_SW1`](configs/partA_SW1.txt), [`partA_R1`](configs/partA_R1.txt)

![Part A topology](images/partA-topology.png)

Verified with `show ip route` (connected + local routes per subinterface), 4/4 pings between VLANs,
and `tracert` showing hop 1 = 192.168.10.1.

![Part A ping and tracert](images/partA-ping-tracert.png)

### Part B - Layer 3 switch with SVIs
One 3560-24PS (`ip routing`) with an SVI per VLAN. No router, no trunk.
Config: [`partB_MLS1`](configs/partB_MLS1.txt)

![Part B topology](images/partB-topology.png)

### Comparison

| | Router-on-a-stick | L3 switch SVI |
|---|---|---|
| Routing | Router, over one shared trunk | Inside the switch |
| Bottleneck | The single trunk link | None external |
| Config | Trunk + subinterfaces | `ip routing` + SVIs |
| Scalability | Poor | Good |
| Best for | Small offices, labs | Campus / enterprise |

### Part C - HSRP with two Layer 3 gateways
MLS1 (priority 110, preempt) and MLS2 (priority 100) share virtual IP .1 per VLAN.
An upstream router R1 (Loopback 8.8.8.8) is reached over two routed links using OSPF area 0.
Configs: [`MLS1`](configs/partC_MLS1.txt), [`MLS2`](configs/partC_MLS2.txt),
[`R1`](configs/partC_R1.txt), [`SW1`](configs/partC_SW1.txt)

![HSRP topology](images/partC-hsrp-topology.png)

Election evidence:

![MLS1 standby brief](images/partC-mls1-standby-brief.png)
![MLS2 standby brief](images/partC-mls2-standby-brief.png)

## Failover test

From PC10 I ran `ping <target> -n 200`, then shut MLS1's trunk ports and routed uplink after about 10 replies
(the Packet Tracer 3560 has no power switch). Packets lost were taken from the ping statistics.

| Run | Target | Timers | Lost / Sent |
|---|---|---|---|
| 1 | 8.8.8.8 | 3s / 10s (default) | 5 / 200 |
| 2 | 192.168.20.10 | 3s / 10s (default) | 6 / 200 |
| 3 | 8.8.8.8 | 3s / 10s (default) | 5 / 200 |
| Recovery (MLS1 restored, preempt) | 8.8.8.8 | 3s / 10s (default) | 14 / 100 |

![Run 1](images/partC-run1-loss.png)
![MLS2 Active during failure](images/partC-mls2-active-during-failure.png)
![Recovery run](images/partC-recovery-loss.png)

### Takeaways
- MLS2 took over the virtual IPs within roughly 5-6 lost pings. Packet Tracer timing is approximate, so treat this as an order of magnitude, not exact seconds.
- Preemption restored MLS1 as Active but cost more packets (14 of 100) than the failover itself. Likely cause (not proven): MLS1 became Active while its OSPF adjacency with R1 was still rebuilding.
- R1 has two equal-cost OSPF paths to each VLAN, so return traffic can use either gateway.

### Not tested yet
- `standby preempt delay minimum 60` to see if it reduces recovery loss
- `standby timers 1 3` to compare failover time with default timers
- HSRP interface tracking on the uplink to R1

## Issues hit
- `ping -t` is not supported in the Packet Tracer PC prompt, so I used `-n`.
- `show` commands fail in config mode; use `end` or `do`.
- The first ping of each test times out on ARP; I warmed ARP up before every failover run.
- A first Run 2 attempt showed 2 lost packets at the start of the ping (ARP, not failover), so I discarded it and redid it.

## Tools
Cisco Packet Tracer, Cisco IOS CLI.
