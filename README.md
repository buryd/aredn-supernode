# AREDN Supernode

Operating notes for an AREDN supernode and for growing a tunnel-based island when radio line of sight is scarce. The Montgomery, Alabama mesh is the worked example. Figures for the live network come from the AREDN world map snapshot taken 28 Nov 2026, 12:05 UTC. One Warner Robins check below still cites the 26 Nov 2026 snapshot.

Official setup guide: [Configuring a Supernode](https://docs.arednmesh.org/en/latest/arednHow-toGuides/supernodes.html).

## What a supernode is

A supernode is a dedicated Cloud Mesh gateway. It sits above one local island and exchanges traffic with other supernodes over WireGuard. Local nodes keep their own routing table. They do not learn a route for every node on every other island.

A supernode is not a higher-power radio. Its radios stay off. One LAN port is a device-to-device cable into a single local mesh.

## When another supernode is warranted

Three conditions have to be true together:

1. The smallest radios on the island are failing under the local routing table (free RAM gone, or a load average that stays above about 1.0). On mixed hardware that has shown up around 100 to 140 nodes in one routing domain.
2. The island cannot already reach a supernode.
3. The group is large enough to be its own island, and the nearest existing gateway is far. A few distant nodes still tunnel to a neighbor. A few dozen nodes with no nearby island to join are the case for a new gateway.

A second supernode on an island that already has one is a backup gateway, not a new region. Adding one to the same routing domain does not shrink that domain. The island has to be split.

State lines, the Cloud Mesh button, and a wish to reach another mesh are not reasons to host one.

On 28 Nov 2026 the map had 106 supernodes and 2,430 nodes in 90 routing islands. The median node was 21 km from the nearest supernode. Only 16 nodes were more than 400 km from any supernode. Twenty-four supernodes had no local node cabled to them, so a station cannot tunnel to those supernodes. Montgomery reaches `NC8Q-OH-SUPERNODE` because `KK4IB` tunnels to `KC4JIR` in Warner Robins, and `KC4JIR` tunnels to `nc8q`. Alabama does not need its own supernode. The survey of where a new one would help is in [Where a new supernode should go](#where-a-new-supernode-should-go).

## Requirements

Site:

- Unmetered, low-latency Internet. Fiber is preferred. A supernode can move about 1 TB a month.
- Uptime near 99.999%. Backup power, a second Internet path, and a second path into the local mesh are the target, added as the island grows.
- A high-bandwidth device-to-device link into one island. If that island has a backbone, attach there.

Hardware: a dedicated Cudy TR3000, OpenWrt One, virtual machine, or MikroTik hAP ac2 or ac3, freshly flashed with the latest nightly build. A hAP ac lite does not have the memory for this role.

The node:

- Name it `CALLSIGN-LOCATION-SUPERNODE`.
- Radios off.
- Reserved or static WAN address.
- No cross-links.
- No tunnels to ordinary nodes. Peers are other supernodes only.
- One or two supernode peers. More than three or four adds traffic without helping the island.

After the name, disabled radios, and WAN address are committed and the node has rebooted:

```
uci -c /etc/config.mesh set aredn.@supernode[0].enable=1
uci -c /etc/config.mesh commit aredn
/usr/local/bin/node-setup
reboot
```

Confirm with `cat /etc/config/aredn`. The file should contain:

```
config supernode
        option enable '1'
```

Peer tunnels are WireGuard. UDP starts at port 6526. Forward that port, or a small range, to the supernode's WAN address.

44Net (`44.0.0.0/9` and `44.128.0.0/10`) is routed across supernodes unless disabled:

```
uci -c /etc/config.mesh set aredn.@supernode[0].44net=0
uci -c /etc/config.mesh commit aredn
/usr/local/bin/node-setup
reboot
```

### Backup Internet and backup mesh

A backup is a second path that stays up when the first fails.

- Internet: a second carrier on a different physical path, such as fiber plus cable, or fiber plus Starlink. The failover router keeps the public address and the UDP forward aimed at the supernode.
- Local mesh: a second cable into a different node on the same island, or a backbone with two ways to reach the site. A tunnel from the supernode to an ordinary node does not count.
- Power: a UPS for short outages, and a generator or a battery bank for longer ones.

A home connection and a UPS is a normal way to start.

## How a standard node reaches a supernode

The node joins the mesh that contains the one ordinary node cabled to the supernode. The path can be radio, a device-to-device cable, or a tunnel, and it can be several hops. Cloud Mesh is on by default. The Cloud Mesh button opens the closest supernode that node can reach.

Traffic between two nodes on the same island stays on the island. Traffic for another island goes up through the local supernode, across supernode tunnels, and down through the far supernode.

Before tunneling a station into Montgomery, check whether it already has a supernode path. Search the node name on the [AREDN world map](https://worldmap.arednmesh.org/). If it is listed, or if its Cloud Mesh button opens a supernode, leave it on that island.

A name on a supernode's mesh page is the Cloud Mesh view. Supernodes list nodes from every island they can reach. Seeing your node there means it has a path to some supernode. It does not mean a direct link to that supernode, and it does not mean you are on that supernode's local island. A direct path shows that supernode, or a node cabled to it, as a neighbor with a device-to-device, radio, or tunnel icon.

## Where Montgomery stations tunnel

Standard nodes tunnel to the tunnel server on the island they are joining. They do not tunnel to a supernode.

For Montgomery that server is `KK4IB-HAPAC2--AL-Main-MGM`. A station that cannot make a radio link gets one tunnel there.

## Which supernode island

`KC4JIR`, `WB4EEL`, and `KK4ZFT` are in Middle Georgia. `KC4JIR` and `WB4EEL` are in Warner Robins. `KK4ZFT` is in Kathleen. `AF4H-Hamshack` is a separate station in Carroll County, west of Atlanta. `AF4H-AREDN-SIMBA3` is a virtual machine pinned in downtown Atlanta.

`KC4JIR` is on the Ohio island of about 120 nodes. The supernodes on that mesh are `NC8Q-OH-SUPERNODE`, `N3FUD-HBGPA-SN`, `KN9U-VA-Supernode`, and `W3VC-pittsburgh-supernode`. `W4KIB-ATL-SUPERNODE` is a different island of 3 nodes: the supernode and its cabled neighbor `W4KIB-01-hap-GWNT-GA`, plus `KE4QCM-1-hap-dklb-ga` one tunnel hop farther. `KC4JIR` is not a neighbor of it. `KN6PLV-supernode-atl` is closer on the map and has no local node, so a station cannot tunnel to it.

Replace the Ohio tunnels with one tunnel to an ordinary node on the Atlanta island. `W4KIB-01-hap-GWNT-GA` is the node cabled to the supernode. `KE4QCM-1-hap-dklb-ga` also joins that island and adds a hop. Do not tunnel to the supernode itself. Montgomery follows because it reaches the supernode through `KC4JIR`. The shared table drops from about 120 nodes to about 22.

Drop Ohio before the Atlanta tunnel is enabled. While both are up, Middle Georgia bridges the two islands and the Ohio table lands on `W4KIB`'s two local stations. A higher tunnel weight does not prevent that. The link still exchanges routes.

1. Have the Atlanta tunnel configured and leave it disabled.
2. Remove `KC4JIR`'s one tunnel to Ohio. A 26 Nov 2026 map snapshot also showed `KC4JIR-HAC2-2-WRGA` linked to `nc8q-hap-ac3`. If that second device still has its own tunnel, remove that too. One leftover tunnel keeps the merge.
3. Enable the single Atlanta tunnel.
4. Open Mesh Status. The count should be about 22, and Cloud Mesh should open `W4KIB`. A count still near 120 means an Ohio tunnel is still up.

Warner Robins and Montgomery stay connected during the gap. `KK4IB` tunnels to `KC4JIR`, not to Ohio. What drops for those minutes is Cloud Mesh. `AF4H` has its own tunnel to `nc8q`. Leaving that tunnel up does not pin `KC4JIR` to Ohio, and it does not move Carroll County onto the Atlanta island.

The gain is routing load, not tunnel speed. Nodes use less RAM and less CPU. A file transfer on the Warner Robins to Montgomery tunnel stays limited by the two Internet connections. Warner Robins is about 160 km from `W4KIB` and about 790 km from the Ohio supernode, so the hop to the gateway may be a few milliseconds shorter.

## Where a new supernode should go

Survey of the 28 Nov 2026 12:05 UTC world map. An island here is one routing domain: every node still connected after supernode-to-supernode links are ignored. A tunnel between ordinary nodes merges those nodes into the same island.

No new supernode is warranted on this map. Every group of more than a few nodes already has a supernode with a local node close enough to accept a tunnel. The islands that look too big are big because those tunnels land on the wrong island. Hosting another supernode beside the existing tunnel does not shrink the table. Moving the tunnel does.

The largest islands were Willamette 383, Bay Area 328, New England 153, Switzerland 148, Southern California 143, Ohio 120, Oklahoma 113, and Vancouver Island 81. Willamette and the Bay Area already have three supernodes each on one island. Another supernode there would not shrink either table. Single-core radios typically strain somewhere around 140 nodes in one domain. Past that, the remedy is to split the island, not to add a gateway to the same one.

Distance below is to the nearest supernode that has a local node. A station tunnels to that local node, not to the supernode.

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

Nashville joins an island that is already 27 nodes and already has `AK4ZX` and `KE4IDH`. West Tennessee is about 110 km from `K4SPB-MEMPHIS-SUPERNODE`, and that supernode has no local node, so the useful step in Memphis is one cabled local node. Chattanooga can take the tunnel until that exists.

`W4KIB` from Montgomery is about 258 km, and from Warner Robins about 156 km. Chattanooga is farther from both. The Atlanta island is 3 nodes today and about 22 after this group moves.

These groups are far from every supernode a station can use, and they are still too small to host:

| Place | Nodes | km to a landable supernode | What to do now |
| --- | --- | --- | --- |
| Costa Rica | 3 | 1,942 (`N4SER-WCF-SUPERNODE`) | Drop the Oklahoma tunnel. Host only after the group grows. |
| Norway, `LA9KY` | 3 | 1,717 (`G7UOD-ENG-SUPERNODE`) | They are on the Ohio island. Leave Ohio. Host only after the group grows. |
| Australia, four cities | 4 | 2,200 or more (New Zealand) | Perth, Adelaide, Brisbane, and Melbourne are one station each. `KN6PLV-supernode-syd` has no local node. Add one landing node in Sydney before any city supernode. |
| Indonesia, `YB4HQ` | 1 | 4,099 | On the Bay Area island today. Drop that tunnel. |
| Northern British Columbia, `VE7SST` | 3 | 744 (`VE6VH-Supernode-YYC`) | Join Calgary. |
| Newfoundland, `VO1BIL` | 1 | 835 (Dartmouth) | Watch. |
| Gaziantep | 1 | 501 (`TA2TME-Ankara-Supernode`) | Join Ankara. |

New England is the one large island with a single supernode. `AB1OC-NE-SUPERNODE` carries 153 nodes and 17 supernode peers, the most peers on the network. A second New England supernode is a spare path to that same island. It does not shrink the table. Moving the Florida and Virginia stations off New England does. Cut the peer count toward two to four before adding the spare.

Supernodes with the most peers on this snapshot: `AB1OC-NE-SUPERNODE` 17, `KD4WLE-CFL-SUPERNODE` 13, `N3FUD-HBGPA-SN` 11, `K1VL-SHREWSBURYVT-SUPERNODE` 11, `KE8BII-SJC-SUPERNODE` 10, `G7UOD-ENG-SUPERNODE` 10, `KN6PLV-supernode-sjc` 9 with no local node, and `HB9BLA-BASEL-SUPERNODE` 9. Central Florida, Ohio, the Bay Area, England, and Switzerland already have more than one supernode on the same island. Extra peers add traffic. They do not shrink those tables. Twenty-four supernodes on this map are transit gateways with no local node, including the KN6PLV sites in Atlanta, Miami, Dallas, and Sydney.

## Robust and resilient

Robust means each link stays up. Resilient means the island still works after a link fails.

Most Montgomery paths have no line of sight, so the tunnels are the mesh. Make each one robust:

- Use `KK4IB` as a tunnel server, not as a camera, phone, or chat host.
- Run Ethernet from the server to its router. Reserve a fixed address and a permanent UDP forward.
- Put a UPS on the server.
- Leave Link Quality Manager on. A radio path that does exist should hold about 15 dB signal-to-noise or better.
- Cable radios that share a house.
- Do not add a second supernode island beside the one you are already on. That merges the routing tables.

Make the island resilient to one house or one provider failing:

- Add a second ordinary server, a hAP ac2 or ac3, at another address on a different Internet provider. Give it a UPS.
- Tunnel the two servers to each other.
- Give every station a preferred tunnel to `KK4IB` and a higher-weight backup tunnel to the second server.
- Give the second server one higher-weight tunnel to a different node on the same island. Stations do not tunnel onward themselves.

This survives a single house or a single provider. It does not survive a loss of Internet across the city. Radio between sites is what would add that resilience later.
