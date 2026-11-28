# AREDN Supernode

Operating notes for an AREDN supernode and for growing a tunnel-based island when radio line of sight is scarce. The Montgomery, Alabama mesh is the worked example.

| Item | Value |
| --- | --- |
| Map snapshot | 28 Nov 2026, 12:05 UTC, [AREDN world map](https://worldmap.arednmesh.org/) |
| Earlier check still cited below | 26 Nov 2026, 21:08 UTC, for `KC4JIR-HAC2-2-WRGA` |
| Official setup guide | [Configuring a Supernode](https://docs.arednmesh.org/en/latest/arednHow-toGuides/supernodes.html) |

## What a supernode is

| Property | Value |
| --- | --- |
| Role | Dedicated Cloud Mesh gateway for one local island |
| Peering | WireGuard to other supernodes only |
| Radios | Off |
| Local attachment | One device-to-device cable into one local mesh |
| Local routing table | Stays on the island. Local nodes do not learn every node on every other island |

## When another supernode is warranted

All three rows have to be true together.

| # | Condition |
| --- | --- |
| 1 | The smallest radios are failing under the local table. Free RAM is gone, or the 15-minute load average stays above about 1.0. On mixed hardware that has shown up around 100 to 140 nodes in one routing domain. |
| 2 | The island cannot already reach a supernode. |
| 3 | The group is large enough to be its own island, and the nearest existing gateway is far. A few distant nodes still tunnel to a neighbor. A few dozen nodes with no nearby island to join are the case for a new gateway. |

| Situation | What it means |
| --- | --- |
| A second supernode on an island that already has one | A backup gateway. It does not shrink that routing domain. The island has to be split. |
| A state line, the Cloud Mesh button, or a wish to reach another mesh | Not a reason to host one. |

| Measure on 28 Nov 2026 | Value |
| --- | --- |
| Supernodes | 106 |
| Nodes | 2,430 |
| Routing islands | 90 |
| Median distance to the nearest supernode | 21 km |
| Nodes more than 400 km from any supernode | 16 |
| Supernodes with no local node | 24. A station cannot tunnel to those. |
| Montgomery's supernode today | `NC8Q-OH-SUPERNODE`, through `KK4IB` to `KC4JIR` to `nc8q` |
| Alabama supernode | Not warranted. See [Where a new supernode should go](#where-a-new-supernode-should-go). |

## Requirements

| Site item | Target |
| --- | --- |
| Internet | Unmetered and low latency. Fiber is preferred. About 1 TB a month. |
| Uptime | Near 99.999%. Add backup power, a second Internet path, and a second path into the local mesh as the island grows. |
| Local mesh | A high-bandwidth device-to-device link into one island. Attach to the backbone when that island has one. |
| Acceptable start | A home connection and a UPS. |

| Hardware | Use |
| --- | --- |
| Cudy TR3000, OpenWrt One, a virtual machine, MikroTik hAP ac2, MikroTik hAP ac3 | Yes. Dedicated box, latest nightly build. |
| hAP ac lite | No. Not enough memory. |

| Node setting | Value |
| --- | --- |
| Name | `CALLSIGN-LOCATION-SUPERNODE` |
| Radios | Off |
| WAN address | Reserved or static |
| Cross-links | None |
| Tunnels to ordinary nodes | None |
| Supernode peers | One or two. More than three or four adds traffic without helping the island. |
| Peer protocol | WireGuard |
| Peer UDP | Starts at 6526. Forward that port, or a small range, to the supernode WAN address. |
| 44Net | `44.0.0.0/9` and `44.128.0.0/10` are routed unless disabled |

Enable the supernode after the name, disabled radios, and WAN address are committed and the node has rebooted:

```
uci -c /etc/config.mesh set aredn.@supernode[0].enable=1
uci -c /etc/config.mesh commit aredn
/usr/local/bin/node-setup
reboot
```

| Check | Expected |
| --- | --- |
| `cat /etc/config/aredn` | A `config supernode` block with `option enable '1'` |

Disable 44Net only when that routing should stop:

```
uci -c /etc/config.mesh set aredn.@supernode[0].44net=0
uci -c /etc/config.mesh commit aredn
/usr/local/bin/node-setup
reboot
```

### Backup Internet and backup mesh

A backup is a second path that stays up when the first fails.

| Path | What counts | What does not count |
| --- | --- | --- |
| Internet | A second carrier on a different physical path, such as fiber plus cable, or fiber plus Starlink. The failover router keeps the public address and the UDP forward aimed at the supernode. | A second address on the same modem. |
| Local mesh | A second cable into a different node on the same island, or a backbone with two ways to reach the site. | A tunnel from the supernode to an ordinary node. |
| Power | A UPS for short outages. A generator or a battery bank for longer ones. | The utility feed alone. |

## How a standard node reaches a supernode

| Question | Answer |
| --- | --- |
| Where the path starts | The one ordinary node cabled to the supernode |
| How the path is built | Radio, a device-to-device cable, or a tunnel, and it can be several hops |
| Cloud Mesh button | On by default. It opens the closest supernode that node can reach. |
| Same-island traffic | Stays on the island |
| Other-island traffic | Up through the local supernode, across supernode tunnels, down through the far supernode |
| Before tunneling a station into Montgomery | Search the node on the [AREDN world map](https://worldmap.arednmesh.org/). If it is listed, or if its Cloud Mesh button opens a supernode, leave it on that island. |

| What you see | What it means |
| --- | --- |
| The node name on a supernode mesh page | Cloud Mesh view. Supernodes list nodes from every island they can reach. The node has a path to some supernode. |
| The supernode, or the node cabled to it, as a neighbor with a device-to-device, radio, or tunnel icon | A direct path to that supernode |
| A name on the page and no such neighbor | Not a direct link, and not that supernode's local island |

## Where Montgomery stations tunnel

| Role | Node |
| --- | --- |
| Tunnel server for Montgomery stations | `KK4IB-HAPAC2--AL-Main-MGM` |
| Where a station with no radio link tunnels | One tunnel to that server |
| Where a station does not tunnel | A supernode |

## Which supernode island

| Station | Place |
| --- | --- |
| `KC4JIR` | Warner Robins, Middle Georgia |
| `WB4EEL` | Warner Robins, Middle Georgia |
| `KK4ZFT` | Kathleen, Middle Georgia |
| `AF4H-Hamshack` | Carroll County, west of Atlanta. Separate from the Warner Robins group. |
| `AF4H-AREDN-SIMBA3` | Virtual machine pinned in downtown Atlanta |

| Island | Nodes | Supernodes and landing nodes | Montgomery relation |
| --- | --- | --- | --- |
| Ohio | about 120 | `NC8Q-OH-SUPERNODE`, `N3FUD-HBGPA-SN`, `KN9U-VA-Supernode`, `W3VC-pittsburgh-supernode` | `KC4JIR` is on this island today |
| Atlanta, `W4KIB` | 3 | Supernode, cabled neighbor `W4KIB-01-hap-GWNT-GA`, and `KE4QCM-1-hap-dklb-ga` one tunnel hop farther | `KC4JIR` is not a neighbor |
| `KN6PLV-supernode-atl` | transit | No local node | Closer on the map. A station cannot tunnel to it. |

| Cutover item | Value |
| --- | --- |
| Tunnel target | One ordinary node on the Atlanta island. Prefer `W4KIB-01-hap-GWNT-GA`. `KE4QCM-1-hap-dklb-ga` joins the same island and adds a hop. |
| Do not tunnel to | The supernode itself |
| How Montgomery follows | `KK4IB` already tunnels to `KC4JIR` |
| Table before | about 120 |
| Table after | about 22 |
| Both tunnels up at once | Middle Georgia bridges the islands and the Ohio table lands on `W4KIB`'s local stations. A higher tunnel weight does not stop that. The link still exchanges routes. |

| Step | Action | Done when |
| --- | --- | --- |
| 1 | Configure the Atlanta tunnel and leave it disabled | The tunnel exists and is off |
| 2 | Remove `KC4JIR`'s one tunnel to Ohio. The 26 Nov 2026 snapshot also showed `KC4JIR-HAC2-2-WRGA` linked to `nc8q-hap-ac3`. Remove that tunnel too if that device still has it. | No Ohio tunnel remains. One leftover tunnel keeps the merge. |
| 3 | Enable the single Atlanta tunnel | One Atlanta tunnel is up |
| 4 | Open Mesh Status | Count about 22, and Cloud Mesh opens `W4KIB`. A count still near 120 means an Ohio tunnel is still up. |

| During the gap | What stays up | What drops |
| --- | --- | --- |
| Warner Robins and Montgomery | The `KK4IB` to `KC4JIR` tunnel. That tunnel does not go to Ohio. | Cloud Mesh, for those minutes |
| `AF4H` tunnel to `nc8q` | Carroll County stays on its own tunnel | Does not pin `KC4JIR` to Ohio, and does not move Carroll County onto Atlanta |

| From Warner Robins | Distance |
| --- | --- |
| `W4KIB` | about 160 km |
| Ohio supernode | about 790 km |

| After the move | Effect |
| --- | --- |
| RAM and CPU | Lower, because the shared table drops from about 120 nodes to about 22 |
| Gateway hop | May be a few milliseconds shorter |
| Warner Robins to Montgomery file transfer | Unchanged. Limited by the two Internet connections. |

## Where a new supernode should go

Survey of the 28 Nov 2026, 12:05 UTC world map. An island is one routing domain: every node still connected after supernode-to-supernode links are ignored. A tunnel between ordinary nodes merges those nodes into the same island.

| Finding | Detail |
| --- | --- |
| New supernodes warranted on this map | None |
| Why the large islands look too big | Ordinary tunnels land on the wrong island |
| What shrinks the table | Moving that tunnel onto a supernode that already has a local node |
| What does not shrink the table | Hosting another supernode beside the existing tunnel |
| Where a station tunnels | The local node cabled to the supernode, not the supernode |
| Single-core strain | Around 140 nodes in one domain. Past that, split the island. |
| Distance column below | Kilometers to the nearest supernode that has a local node |

| Island | Nodes | Supernodes already on it |
| --- | --- | --- |
| Willamette | 383 | 3 |
| Bay Area | 328 | 3 |
| New England | 153 | 1 |
| Switzerland | 148 | 2 |
| Southern California | 143 | 2 |
| Ohio / PA / VA | 120 | 4 |
| Oklahoma | 113 | 1 |
| Vancouver Island | 81 | 1 |

| Group | Nodes | On this island now | Land on | km |
| --- | --- | --- | --- | --- |
| Nashville area | 32 | New Jersey (70) | Chattanooga, `AK4ZX-CHA-SUPERNODE` | 188 |
| West Tennessee | 7 | New Jersey (70) | Chattanooga, or a new local node at Memphis | 347 |
| Montgomery and Middle Georgia | 19 | Ohio (120) | Atlanta, `W4KIB-ATL-SUPERNODE` | 186 |
| Northern Utah, K7RPT | 10 | Willamette (383) | Salt Lake, `KD7ZWV-SLC-SUPERNODE` | 92 |
| Utah County, KG7QWU | 4 | Hawaii (26) | Utah County, `KK7LLM-UTCO-SUPERNODE` | 28 |
| North Bay, KJ6DLF | 7 | Arizona (55) | Bay Area, `KN6PLV-Starlink-supernode` | 31 |
| Lakewood Ranch, Florida | 5 | New England (153) | West Central Florida, `N4SER-WCF-SUPERNODE` | 52 |
| Inland Southern California | 5 | Hawaii (26) | Southern California, `W6BI-SOCAL-SUPERNODE` | 93 |
| Western Massachusetts | 4 | Ohio (120) | New England, `AB1OC-NE-SUPERNODE` | 113 |
| Albuquerque | 3 | Oklahoma (113) | New Mexico, `NM5XD-DAC_ARES-SUPERNODE` | 327 |
| Houston | 3 | Oklahoma (113) | North Texas, `KE5YZP-NTX-SUPERNODE` | 383 |
| Scotland | 4 | England and Turkey (51) | Ireland, `EI4FNB-IRL-SUPERNODE` | 382 |

| Place | Fact |
| --- | --- |
| Nashville | Joins an island of 27 that already has `AK4ZX` and `KE4IDH` |
| West Tennessee | About 110 km from `K4SPB-MEMPHIS-SUPERNODE`. That supernode has no local node. Add one cabled local node there, or tunnel to Chattanooga until it exists. |
| Montgomery to `W4KIB` | about 258 km |
| Warner Robins to `W4KIB` | about 156 km |
| Chattanooga | Farther from both Montgomery and Warner Robins than `W4KIB` |
| Atlanta island after the move | 3 nodes today, about 22 after this group moves |

Groups that are far from every supernode a station can use, and still too small to host:

| Place | Nodes | km to a landable supernode | What to do now |
| --- | --- | --- | --- |
| Costa Rica | 3 | 1,942 (`N4SER-WCF-SUPERNODE`) | Drop the Oklahoma tunnel. Host only after the group grows. |
| Norway, `LA9KY` | 3 | 1,717 (`G7UOD-ENG-SUPERNODE`) | They are on the Ohio island. Leave Ohio. Host only after the group grows. |
| Australia, four cities | 4 | 2,200 or more (New Zealand) | Perth, Adelaide, Brisbane, and Melbourne are one station each. `KN6PLV-supernode-syd` has no local node. Add one landing node in Sydney before any city supernode. |
| Indonesia, `YB4HQ` | 1 | 4,099 | On the Bay Area island today. Drop that tunnel. |
| Northern British Columbia, `VE7SST` | 3 | 744 (`VE6VH-Supernode-YYC`) | Join Calgary. |
| Newfoundland, `VO1BIL` | 1 | 835 (Dartmouth) | Watch. |
| Gaziantep | 1 | 501 (`TA2TME-Ankara-Supernode`) | Join Ankara. |

| New England item | Value |
| --- | --- |
| Supernodes on the island | 1, `AB1OC-NE-SUPERNODE` |
| Nodes | 153 |
| Supernode peers | 17, the most on the network |
| A second New England supernode | A spare path to the same island. It does not shrink the table. |
| What does shrink the table | Moving the Florida and Virginia stations off New England |
| Before adding the spare | Cut the peer count toward two to four |

| Supernode | Peers | Note |
| --- | --- | --- |
| `AB1OC-NE-SUPERNODE` | 17 | Only supernode on an island of 153 |
| `KD4WLE-CFL-SUPERNODE` | 13 | Central Florida already shares an island with other supernodes |
| `N3FUD-HBGPA-SN` | 11 | One of four supernodes on the Ohio island |
| `K1VL-SHREWSBURYVT-SUPERNODE` | 11 | Peers into New England, which already has `AB1OC` |
| `KE8BII-SJC-SUPERNODE` | 10 | Bay Area already has three supernodes on one island |
| `G7UOD-ENG-SUPERNODE` | 10 | England already shares an island with other supernodes |
| `KN6PLV-supernode-sjc` | 9 | No local node. Transit PoP. |
| `HB9BLA-BASEL-SUPERNODE` | 9 | Switzerland already has two supernodes on an island of 148 |

| Peer fact | Value |
| --- | --- |
| Past four peers | Each extra peer adds traffic and does not shrink a local table |
| Islands that already have more than one supernode | Central Florida, Ohio, the Bay Area, England, Switzerland |
| Transit supernodes with no local node | 24, including the KN6PLV sites in Atlanta, Miami, Dallas, and Sydney |

## Robust and resilient

| Word | Meaning |
| --- | --- |
| Robust | Each link stays up |
| Resilient | The island still works after a link fails |

Most Montgomery paths have no line of sight, so the tunnels are the mesh.

| Robust practice | Setting |
| --- | --- |
| `KK4IB` role | Tunnel server. Not a camera, phone, or chat host. |
| Server uplink | Ethernet to its router. Reserved address. Permanent UDP forward. |
| Power | UPS on the server |
| Link Quality Manager | On |
| A radio path that does exist | About 15 dB signal-to-noise or better |
| Radios that share a house | Cabled |
| A second supernode island beside the one already in use | Do not add one. That merges the routing tables. |

| Resilient practice | Setting |
| --- | --- |
| Second server | An ordinary hAP ac2 or ac3, at another address, on a different Internet provider, with a UPS |
| Between the servers | One tunnel |
| Each station | Preferred tunnel to `KK4IB`. Higher-weight backup tunnel to the second server. |
| Second server's island path | One higher-weight tunnel to a different node on the same island. Stations do not tunnel onward themselves. |

| Failure | Covered |
| --- | --- |
| One house, or one provider | Yes |
| Internet down across the city | No. Radio between sites would add that later. |
