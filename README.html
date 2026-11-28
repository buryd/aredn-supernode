<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>AREDN Supernode</title>
<style>
body { font-family: Segoe UI, sans-serif; max-width: 1100px; margin: 1.5rem auto; padding: 0 1rem; color: #1a1a1a; }
table { border-collapse: collapse; width: 100%; margin: 0 0 1.25rem; }
caption { text-align: left; font-weight: 650; font-size: 1.15rem; margin: 0 0 0.35rem; }
th, td { border: 1px solid #888; padding: 0.4rem 0.6rem; vertical-align: top; text-align: left; }
th { background: #ececec; }
pre { margin: 0; white-space: pre-wrap; font-family: Consolas, monospace; }
</style>
</head>
<body>
<table>
  <caption>AREDN Supernode. Operating notes for an AREDN supernode and for growing a tunnel-based island when radio line of sight is scarce. The Montgomery, Alabama mesh is the worked example.</caption>
  <thead>
    <tr><th>Item</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Map snapshot</td><td>28 Nov 2026, 12:05 UTC, <a href="https://worldmap.arednmesh.org/">AREDN world map</a></td></tr>
    <tr><td>Earlier check still cited below</td><td>26 Nov 2026, 21:08 UTC, for <code>KC4JIR-HAC2-2-WRGA</code></td></tr>
    <tr><td>Official setup guide</td><td><a href="https://docs.arednmesh.org/en/latest/arednHow-toGuides/supernodes.html">Configuring a Supernode</a></td></tr>
  </tbody>
</table>
<table>
  <caption>What a supernode is</caption>
  <thead>
    <tr><th>Property</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Role</td><td>Dedicated Cloud Mesh gateway for one local island</td></tr>
    <tr><td>Peering</td><td>WireGuard to other supernodes only</td></tr>
    <tr><td>Radios</td><td>Off</td></tr>
    <tr><td>Local attachment</td><td>One device-to-device cable into one local mesh</td></tr>
    <tr><td>Local routing table</td><td>Stays on the island. Local nodes do not learn every node on every other island</td></tr>
  </tbody>
</table>
<table>
  <caption>When another supernode is warranted. All three rows have to be true together.</caption>
  <thead>
    <tr><th>#</th><th>Condition</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>The smallest radios are failing under the local table. Free RAM is gone, or the 15-minute load average stays above about 1.0. On mixed hardware that has shown up around 100 to 140 nodes in one routing domain.</td></tr>
    <tr><td>2</td><td>The island cannot already reach a supernode.</td></tr>
    <tr><td>3</td><td>The group is large enough to be its own island, and the nearest existing gateway is far. A few distant nodes still tunnel to a neighbor. A few dozen nodes with no nearby island to join are the case for a new gateway.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Situation</th><th>What it means</th></tr>
  </thead>
  <tbody>
    <tr><td>A second supernode on an island that already has one</td><td>A backup gateway. It does not shrink that routing domain. The island has to be split.</td></tr>
    <tr><td>A state line, the Cloud Mesh button, or a wish to reach another mesh</td><td>Not a reason to host one.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Measure on 28 Nov 2026</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Supernodes</td><td>106</td></tr>
    <tr><td>Nodes</td><td>2,430</td></tr>
    <tr><td>Routing islands</td><td>90</td></tr>
    <tr><td>Median distance to the nearest supernode</td><td>21 km</td></tr>
    <tr><td>Nodes more than 400 km from any supernode</td><td>16</td></tr>
    <tr><td>Supernodes with no local node</td><td>24. A station cannot tunnel to those.</td></tr>
    <tr><td>Montgomery's supernode today</td><td><code>NC8Q-OH-SUPERNODE</code>, through <code>KK4IB</code> to <code>KC4JIR</code> to <code>nc8q</code></td></tr>
    <tr><td>Alabama supernode</td><td>Not warranted. See <a href="#where-a-new-supernode-should-go">Where a new supernode should go</a>.</td></tr>
  </tbody>
</table>
<table>
  <caption>Requirements</caption>
  <thead>
    <tr><th>Site item</th><th>Target</th></tr>
  </thead>
  <tbody>
    <tr><td>Internet</td><td>Unmetered and low latency. Fiber is preferred. About 1 TB a month.</td></tr>
    <tr><td>Uptime</td><td>Near 99.999%. Add backup power, a second Internet path, and a second path into the local mesh as the island grows.</td></tr>
    <tr><td>Local mesh</td><td>A high-bandwidth device-to-device link into one island. Attach to the backbone when that island has one.</td></tr>
    <tr><td>Acceptable start</td><td>A home connection and a UPS.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Hardware</th><th>Use</th></tr>
  </thead>
  <tbody>
    <tr><td>Cudy TR3000, OpenWrt One, a virtual machine, MikroTik hAP ac2, MikroTik hAP ac3</td><td>Yes. Dedicated box, latest nightly build.</td></tr>
    <tr><td>hAP ac lite</td><td>No. Not enough memory.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Node setting</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Name</td><td><code>CALLSIGN-LOCATION-SUPERNODE</code></td></tr>
    <tr><td>Radios</td><td>Off</td></tr>
    <tr><td>WAN address</td><td>Reserved or static</td></tr>
    <tr><td>Cross-links</td><td>None</td></tr>
    <tr><td>Tunnels to ordinary nodes</td><td>None</td></tr>
    <tr><td>Supernode peers</td><td>One or two. More than three or four adds traffic without helping the island.</td></tr>
    <tr><td>Peer protocol</td><td>WireGuard</td></tr>
    <tr><td>Peer UDP</td><td>Starts at 6526. Forward that port, or a small range, to the supernode WAN address.</td></tr>
    <tr><td>44Net</td><td><code>44.0.0.0/9</code> and <code>44.128.0.0/10</code> are routed unless disabled</td></tr>
  </tbody>
</table>
<table>
  <caption>Command</caption>
  <thead><tr><th>Run on the node</th></tr></thead>
  <tbody><tr><td><pre>uci -c /etc/config.mesh set aredn.@supernode[0].enable=1
uci -c /etc/config.mesh commit aredn
/usr/local/bin/node-setup
reboot</pre></td></tr></tbody>
</table>
<table>
  <thead>
    <tr><th>Check</th><th>Expected</th></tr>
  </thead>
  <tbody>
    <tr><td><code>cat /etc/config/aredn</code></td><td>A <code>config supernode</code> block with <code>option enable '1'</code></td></tr>
  </tbody>
</table>
<table>
  <caption>Command</caption>
  <thead><tr><th>Run on the node</th></tr></thead>
  <tbody><tr><td><pre>uci -c /etc/config.mesh set aredn.@supernode[0].44net=0
uci -c /etc/config.mesh commit aredn
/usr/local/bin/node-setup
reboot</pre></td></tr></tbody>
</table>
<table>
  <caption>Backup Internet and backup mesh. A backup is a second path that stays up when the first fails.</caption>
  <thead>
    <tr><th>Path</th><th>What counts</th><th>What does not count</th></tr>
  </thead>
  <tbody>
    <tr><td>Internet</td><td>A second carrier on a different physical path, such as fiber plus cable, or fiber plus Starlink. The failover router keeps the public address and the UDP forward aimed at the supernode.</td><td>A second address on the same modem.</td></tr>
    <tr><td>Local mesh</td><td>A second cable into a different node on the same island, or a backbone with two ways to reach the site.</td><td>A tunnel from the supernode to an ordinary node.</td></tr>
    <tr><td>Power</td><td>A UPS for short outages. A generator or a battery bank for longer ones.</td><td>The utility feed alone.</td></tr>
  </tbody>
</table>
<table>
  <caption>How a standard node reaches a supernode</caption>
  <thead>
    <tr><th>Question</th><th>Answer</th></tr>
  </thead>
  <tbody>
    <tr><td>Where the path starts</td><td>The one ordinary node cabled to the supernode</td></tr>
    <tr><td>How the path is built</td><td>Radio, a device-to-device cable, or a tunnel, and it can be several hops</td></tr>
    <tr><td>Cloud Mesh button</td><td>On by default. It opens the closest supernode that node can reach.</td></tr>
    <tr><td>Same-island traffic</td><td>Stays on the island</td></tr>
    <tr><td>Other-island traffic</td><td>Up through the local supernode, across supernode tunnels, down through the far supernode</td></tr>
    <tr><td>Before tunneling a station into Montgomery</td><td>Search the node on the <a href="https://worldmap.arednmesh.org/">AREDN world map</a>. If it is listed, or if its Cloud Mesh button opens a supernode, leave it on that island.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>What you see</th><th>What it means</th></tr>
  </thead>
  <tbody>
    <tr><td>The node name on a supernode mesh page</td><td>Cloud Mesh view. Supernodes list nodes from every island they can reach. The node has a path to some supernode.</td></tr>
    <tr><td>The supernode, or the node cabled to it, as a neighbor with a device-to-device, radio, or tunnel icon</td><td>A direct path to that supernode</td></tr>
    <tr><td>A name on the page and no such neighbor</td><td>Not a direct link, and not that supernode's local island</td></tr>
  </tbody>
</table>
<table>
  <caption>Where Montgomery stations tunnel</caption>
  <thead>
    <tr><th>Role</th><th>Node</th></tr>
  </thead>
  <tbody>
    <tr><td>Tunnel server for Montgomery stations</td><td><code>KK4IB-HAPAC2--AL-Main-MGM</code></td></tr>
    <tr><td>Where a station with no radio link tunnels</td><td>One tunnel to that server</td></tr>
    <tr><td>Where a station does not tunnel</td><td>A supernode</td></tr>
  </tbody>
</table>
<table>
  <caption>Which supernode island</caption>
  <thead>
    <tr><th>Station</th><th>Place</th></tr>
  </thead>
  <tbody>
    <tr><td><code>KC4JIR</code></td><td>Warner Robins, Middle Georgia</td></tr>
    <tr><td><code>WB4EEL</code></td><td>Warner Robins, Middle Georgia</td></tr>
    <tr><td><code>KK4ZFT</code></td><td>Kathleen, Middle Georgia</td></tr>
    <tr><td><code>AF4H-Hamshack</code></td><td>Carroll County, west of Atlanta. Separate from the Warner Robins group.</td></tr>
    <tr><td><code>AF4H-AREDN-SIMBA3</code></td><td>Virtual machine pinned in downtown Atlanta</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Island</th><th>Nodes</th><th>Supernodes and landing nodes</th><th>Montgomery relation</th></tr>
  </thead>
  <tbody>
    <tr><td>Ohio</td><td>about 120</td><td><code>NC8Q-OH-SUPERNODE</code>, <code>N3FUD-HBGPA-SN</code>, <code>KN9U-VA-Supernode</code>, <code>W3VC-pittsburgh-supernode</code></td><td><code>KC4JIR</code> is on this island today</td></tr>
    <tr><td>Atlanta, <code>W4KIB</code></td><td>3</td><td>Supernode, cabled neighbor <code>W4KIB-01-hap-GWNT-GA</code>, and <code>KE4QCM-1-hap-dklb-ga</code> one tunnel hop farther</td><td><code>KC4JIR</code> is not a neighbor</td></tr>
    <tr><td><code>KN6PLV-supernode-atl</code></td><td>transit</td><td>No local node</td><td>Closer on the map. A station cannot tunnel to it.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Cutover item</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Tunnel target</td><td>One ordinary node on the Atlanta island. Prefer <code>W4KIB-01-hap-GWNT-GA</code>. <code>KE4QCM-1-hap-dklb-ga</code> joins the same island and adds a hop.</td></tr>
    <tr><td>Do not tunnel to</td><td>The supernode itself</td></tr>
    <tr><td>How Montgomery follows</td><td><code>KK4IB</code> already tunnels to <code>KC4JIR</code></td></tr>
    <tr><td>Table before</td><td>about 120</td></tr>
    <tr><td>Table after</td><td>about 22</td></tr>
    <tr><td>Both tunnels up at once</td><td>Middle Georgia bridges the islands and the Ohio table lands on <code>W4KIB</code>'s local stations. A higher tunnel weight does not stop that. The link still exchanges routes.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Step</th><th>Action</th><th>Done when</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>Configure the Atlanta tunnel and leave it disabled</td><td>The tunnel exists and is off</td></tr>
    <tr><td>2</td><td>Remove <code>KC4JIR</code>'s one tunnel to Ohio. The 26 Nov 2026 snapshot also showed <code>KC4JIR-HAC2-2-WRGA</code> linked to <code>nc8q-hap-ac3</code>. Remove that tunnel too if that device still has it.</td><td>No Ohio tunnel remains. One leftover tunnel keeps the merge.</td></tr>
    <tr><td>3</td><td>Enable the single Atlanta tunnel</td><td>One Atlanta tunnel is up</td></tr>
    <tr><td>4</td><td>Open Mesh Status</td><td>Count about 22, and Cloud Mesh opens <code>W4KIB</code>. A count still near 120 means an Ohio tunnel is still up.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>During the gap</th><th>What stays up</th><th>What drops</th></tr>
  </thead>
  <tbody>
    <tr><td>Warner Robins and Montgomery</td><td>The <code>KK4IB</code> to <code>KC4JIR</code> tunnel. That tunnel does not go to Ohio.</td><td>Cloud Mesh, for those minutes</td></tr>
    <tr><td><code>AF4H</code> tunnel to <code>nc8q</code></td><td>Carroll County stays on its own tunnel</td><td>Does not pin <code>KC4JIR</code> to Ohio, and does not move Carroll County onto Atlanta</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>From Warner Robins</th><th>Distance</th></tr>
  </thead>
  <tbody>
    <tr><td><code>W4KIB</code></td><td>about 160 km</td></tr>
    <tr><td>Ohio supernode</td><td>about 790 km</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>After the move</th><th>Effect</th></tr>
  </thead>
  <tbody>
    <tr><td>RAM and CPU</td><td>Lower, because the shared table drops from about 120 nodes to about 22</td></tr>
    <tr><td>Gateway hop</td><td>May be a few milliseconds shorter</td></tr>
    <tr><td>Warner Robins to Montgomery file transfer</td><td>Unchanged. Limited by the two Internet connections.</td></tr>
  </tbody>
</table>
<table>
  <caption id="where-a-new-supernode-should-go">Where a new supernode should go. Survey of the 28 Nov 2026, 12:05 UTC world map. An island is one routing domain: every node still connected after supernode-to-supernode links are ignored. A tunnel between ordinary nodes merges those nodes into the same island.</caption>
  <thead>
    <tr><th>Finding</th><th>Detail</th></tr>
  </thead>
  <tbody>
    <tr><td>New supernodes warranted on this map</td><td>None</td></tr>
    <tr><td>Why the large islands look too big</td><td>Ordinary tunnels land on the wrong island</td></tr>
    <tr><td>What shrinks the table</td><td>Moving that tunnel onto a supernode that already has a local node</td></tr>
    <tr><td>What does not shrink the table</td><td>Hosting another supernode beside the existing tunnel</td></tr>
    <tr><td>Where a station tunnels</td><td>The local node cabled to the supernode, not the supernode</td></tr>
    <tr><td>Single-core strain</td><td>Around 140 nodes in one domain. Past that, split the island.</td></tr>
    <tr><td>Distance column below</td><td>Kilometers to the nearest supernode that has a local node</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Island</th><th>Nodes</th><th>Supernodes already on it</th></tr>
  </thead>
  <tbody>
    <tr><td>Willamette</td><td>383</td><td>3</td></tr>
    <tr><td>Bay Area</td><td>328</td><td>3</td></tr>
    <tr><td>New England</td><td>153</td><td>1</td></tr>
    <tr><td>Switzerland</td><td>148</td><td>2</td></tr>
    <tr><td>Southern California</td><td>143</td><td>2</td></tr>
    <tr><td>Ohio / PA / VA</td><td>120</td><td>4</td></tr>
    <tr><td>Oklahoma</td><td>113</td><td>1</td></tr>
    <tr><td>Vancouver Island</td><td>81</td><td>1</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Group</th><th>Nodes</th><th>On this island now</th><th>Land on</th><th>km</th></tr>
  </thead>
  <tbody>
    <tr><td>Nashville area</td><td>32</td><td>New Jersey (70)</td><td>Chattanooga, <code>AK4ZX-CHA-SUPERNODE</code></td><td>188</td></tr>
    <tr><td>West Tennessee</td><td>7</td><td>New Jersey (70)</td><td>Chattanooga, or a new local node at Memphis</td><td>347</td></tr>
    <tr><td>Montgomery and Middle Georgia</td><td>19</td><td>Ohio (120)</td><td>Atlanta, <code>W4KIB-ATL-SUPERNODE</code></td><td>186</td></tr>
    <tr><td>Northern Utah, K7RPT</td><td>10</td><td>Willamette (383)</td><td>Salt Lake, <code>KD7ZWV-SLC-SUPERNODE</code></td><td>92</td></tr>
    <tr><td>Utah County, KG7QWU</td><td>4</td><td>Hawaii (26)</td><td>Utah County, <code>KK7LLM-UTCO-SUPERNODE</code></td><td>28</td></tr>
    <tr><td>North Bay, KJ6DLF</td><td>7</td><td>Arizona (55)</td><td>Bay Area, <code>KN6PLV-Starlink-supernode</code></td><td>31</td></tr>
    <tr><td>Lakewood Ranch, Florida</td><td>5</td><td>New England (153)</td><td>West Central Florida, <code>N4SER-WCF-SUPERNODE</code></td><td>52</td></tr>
    <tr><td>Inland Southern California</td><td>5</td><td>Hawaii (26)</td><td>Southern California, <code>W6BI-SOCAL-SUPERNODE</code></td><td>93</td></tr>
    <tr><td>Western Massachusetts</td><td>4</td><td>Ohio (120)</td><td>New England, <code>AB1OC-NE-SUPERNODE</code></td><td>113</td></tr>
    <tr><td>Albuquerque</td><td>3</td><td>Oklahoma (113)</td><td>New Mexico, <code>NM5XD-DAC_ARES-SUPERNODE</code></td><td>327</td></tr>
    <tr><td>Houston</td><td>3</td><td>Oklahoma (113)</td><td>North Texas, <code>KE5YZP-NTX-SUPERNODE</code></td><td>383</td></tr>
    <tr><td>Scotland</td><td>4</td><td>England and Turkey (51)</td><td>Ireland, <code>EI4FNB-IRL-SUPERNODE</code></td><td>382</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Place</th><th>Fact</th></tr>
  </thead>
  <tbody>
    <tr><td>Nashville</td><td>Joins an island of 27 that already has <code>AK4ZX</code> and <code>KE4IDH</code></td></tr>
    <tr><td>West Tennessee</td><td>About 110 km from <code>K4SPB-MEMPHIS-SUPERNODE</code>. That supernode has no local node. Add one cabled local node there, or tunnel to Chattanooga until it exists.</td></tr>
    <tr><td>Montgomery to <code>W4KIB</code></td><td>about 258 km</td></tr>
    <tr><td>Warner Robins to <code>W4KIB</code></td><td>about 156 km</td></tr>
    <tr><td>Chattanooga</td><td>Farther from both Montgomery and Warner Robins than <code>W4KIB</code></td></tr>
    <tr><td>Atlanta island after the move</td><td>3 nodes today, about 22 after this group moves</td></tr>
  </tbody>
</table>
<table>
  <caption>Groups that are far from every supernode a station can use, and still too small to host:</caption>
  <thead>
    <tr><th>Place</th><th>Nodes</th><th>km to a landable supernode</th><th>What to do now</th></tr>
  </thead>
  <tbody>
    <tr><td>Costa Rica</td><td>3</td><td>1,942 (<code>N4SER-WCF-SUPERNODE</code>)</td><td>Drop the Oklahoma tunnel. Host only after the group grows.</td></tr>
    <tr><td>Norway, <code>LA9KY</code></td><td>3</td><td>1,717 (<code>G7UOD-ENG-SUPERNODE</code>)</td><td>They are on the Ohio island. Leave Ohio. Host only after the group grows.</td></tr>
    <tr><td>Australia, four cities</td><td>4</td><td>2,200 or more (New Zealand)</td><td>Perth, Adelaide, Brisbane, and Melbourne are one station each. <code>KN6PLV-supernode-syd</code> has no local node. Add one landing node in Sydney before any city supernode.</td></tr>
    <tr><td>Indonesia, <code>YB4HQ</code></td><td>1</td><td>4,099</td><td>On the Bay Area island today. Drop that tunnel.</td></tr>
    <tr><td>Northern British Columbia, <code>VE7SST</code></td><td>3</td><td>744 (<code>VE6VH-Supernode-YYC</code>)</td><td>Join Calgary.</td></tr>
    <tr><td>Newfoundland, <code>VO1BIL</code></td><td>1</td><td>835 (Dartmouth)</td><td>Watch.</td></tr>
    <tr><td>Gaziantep</td><td>1</td><td>501 (<code>TA2TME-Ankara-Supernode</code>)</td><td>Join Ankara.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>New England item</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Supernodes on the island</td><td>1, <code>AB1OC-NE-SUPERNODE</code></td></tr>
    <tr><td>Nodes</td><td>153</td></tr>
    <tr><td>Supernode peers</td><td>17, the most on the network</td></tr>
    <tr><td>A second New England supernode</td><td>A spare path to the same island. It does not shrink the table.</td></tr>
    <tr><td>What does shrink the table</td><td>Moving the Florida and Virginia stations off New England</td></tr>
    <tr><td>Before adding the spare</td><td>Cut the peer count toward two to four</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Supernode</th><th>Peers</th><th>Note</th></tr>
  </thead>
  <tbody>
    <tr><td><code>AB1OC-NE-SUPERNODE</code></td><td>17</td><td>Only supernode on an island of 153</td></tr>
    <tr><td><code>KD4WLE-CFL-SUPERNODE</code></td><td>13</td><td>Central Florida already shares an island with other supernodes</td></tr>
    <tr><td><code>N3FUD-HBGPA-SN</code></td><td>11</td><td>One of four supernodes on the Ohio island</td></tr>
    <tr><td><code>K1VL-SHREWSBURYVT-SUPERNODE</code></td><td>11</td><td>Peers into New England, which already has <code>AB1OC</code></td></tr>
    <tr><td><code>KE8BII-SJC-SUPERNODE</code></td><td>10</td><td>Bay Area already has three supernodes on one island</td></tr>
    <tr><td><code>G7UOD-ENG-SUPERNODE</code></td><td>10</td><td>England already shares an island with other supernodes</td></tr>
    <tr><td><code>KN6PLV-supernode-sjc</code></td><td>9</td><td>No local node. Transit PoP.</td></tr>
    <tr><td><code>HB9BLA-BASEL-SUPERNODE</code></td><td>9</td><td>Switzerland already has two supernodes on an island of 148</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Peer fact</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Past four peers</td><td>Each extra peer adds traffic and does not shrink a local table</td></tr>
    <tr><td>Islands that already have more than one supernode</td><td>Central Florida, Ohio, the Bay Area, England, Switzerland</td></tr>
    <tr><td>Transit supernodes with no local node</td><td>24, including the KN6PLV sites in Atlanta, Miami, Dallas, and Sydney</td></tr>
  </tbody>
</table>
<table>
  <caption>Robust and resilient</caption>
  <thead>
    <tr><th>Word</th><th>Meaning</th></tr>
  </thead>
  <tbody>
    <tr><td>Robust</td><td>Each link stays up</td></tr>
    <tr><td>Resilient</td><td>The island still works after a link fails</td></tr>
  </tbody>
</table>
<table>
  <caption>Most Montgomery paths have no line of sight, so the tunnels are the mesh.</caption>
  <thead>
    <tr><th>Robust practice</th><th>Setting</th></tr>
  </thead>
  <tbody>
    <tr><td><code>KK4IB</code> role</td><td>Tunnel server. Not a camera, phone, or chat host.</td></tr>
    <tr><td>Server uplink</td><td>Ethernet to its router. Reserved address. Permanent UDP forward.</td></tr>
    <tr><td>Power</td><td>UPS on the server</td></tr>
    <tr><td>Link Quality Manager</td><td>On</td></tr>
    <tr><td>A radio path that does exist</td><td>About 15 dB signal-to-noise or better</td></tr>
    <tr><td>Radios that share a house</td><td>Cabled</td></tr>
    <tr><td>A second supernode island beside the one already in use</td><td>Do not add one. That merges the routing tables.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Resilient practice</th><th>Setting</th></tr>
  </thead>
  <tbody>
    <tr><td>Second server</td><td>An ordinary hAP ac2 or ac3, at another address, on a different Internet provider, with a UPS</td></tr>
    <tr><td>Between the servers</td><td>One tunnel</td></tr>
    <tr><td>Each station</td><td>Preferred tunnel to <code>KK4IB</code>. Higher-weight backup tunnel to the second server.</td></tr>
    <tr><td>Second server's island path</td><td>One higher-weight tunnel to a different node on the same island. Stations do not tunnel onward themselves.</td></tr>
  </tbody>
</table>
<table>
  <thead>
    <tr><th>Failure</th><th>Covered</th></tr>
  </thead>
  <tbody>
    <tr><td>One house, or one provider</td><td>Yes</td></tr>
    <tr><td>Internet down across the city</td><td>No. Radio between sites would add that later.</td></tr>
  </tbody>
</table>
</body>
</html>
