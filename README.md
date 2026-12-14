# Network Troubleshooting Case Study: Diagnosing Intermittent TCP Connectivity Failures

## Executive Summary

This project documents the systematic investigation of an intermittent network connectivity issue affecting the primary LAN of an ASUS GT-BE19000AI running ASUSWRT-Merlin.

Although affected devices maintained basic IP connectivity and DNS resolution, certain TCP connections failed to establish, preventing normal web browsing. Meanwhile, two separate VLANs utilizing WireGuard VPN tunnels remained fully operational.

Through network segmentation analysis, Linux diagnostics, protocol testing, firewall inspection, resource monitoring and controlled configuration changes, the investigation narrowed the problem to the router's proprietary traffic inspection infrastructure, specifically the ARK and Trend Micro DPI/IPS subsystems.

Connectivity was restored without rebooting the router by disabling the associated inspection features.

The objective of this case study is to demonstrate a structured, evidence-driven approach to troubleshooting complex network failures.

## 1. Technical Skills Demonstrated

- Network troubleshooting using the OSI model
- TCP/IP protocol analysis
- VLAN segmentation
- Policy-based routing
- WireGuard VPN architecture
- Linux network administration
- Firewall and NAT analysis
- Connection tracking analysis
- DNS troubleshooting
- Deep Packet Inspection (DPI)
- Intrusion Prevention Systems (IPS)
- Kernel module and process analysis
- System log correlation
- Hypothesis-driven troubleshooting
- Root cause analysis
- Post-remediation validation

## 2. Network Environment

| Component | Configuration |
|---|---|
| Router | ASUS ROG GT-BE19000AI |
| Firmware | ASUSWRT-Merlin 3006.102.9_0 |
| Operating system | Embedded Linux |
| Main LAN | 192.168.50.0/24 |
| VPN VLAN 1 | 192.168.52.0/24 |
| VPN VLAN 2 | 192.168.53.0/24 |
| VPN provider | Mullvad |
| VPN protocol | WireGuard |
| WAN interface | eth1 |
| Main LAN bridge | br0 |
| VLAN bridges | br56 and br57 |
| DNS | Cloudflare, Google and Pi-hole |
| Firewall | Linux netfilter/iptables |

### Logical Network Architecture

```mermaid
flowchart TD
    A["Main LAN<br/>192.168.50.0/24<br/>br0"]
    B["VPN VLAN 1<br/>192.168.52.0/24<br/>br56"]
    C["VPN VLAN 2<br/>192.168.53.0/24<br/>br57"]

    A --> D["Main Routing Table"]
    B --> E["Policy-Based Routing"]
    C --> E

    D --> F["Direct WAN Processing<br/>ARK / DPI Inspection"]
    E --> G["WireGuard Tunnel<br/>wgc1"]

    F --> H["WAN Interface<br/>eth1"]
    G --> H

    H --> I["Internet"]

    style A fill:#fee2e2,color:#991b1b
    style F fill:#fef3c7,color:#92400e
    style B fill:#dcfce7,color:#166534
    style C fill:#dcfce7,color:#166534
    style G fill:#dcfce7,color:#166534
```

The diagram represents the logical traffic paths. The exact internal packet-processing hooks used by the proprietary inspection modules have not been independently verified.

## 3. Problem Statement

After rebooting the router, all network services operated normally for a period of time.

Eventually, every device on the primary LAN experienced a loss of normal internet browsing functionality.

However, several network services remained operational during the outage.

| Service or test | Status during outage |
|---|---|
| Local network connectivity | Working |
| Default gateway reachability | Working |
| External ICMP connectivity | Working |
| DNS resolution | Working |
| Selected TCP connections | Working |
| Other TCP connections | Failing |
| HTTPS browsing | Impaired |
| WireGuard VLAN connectivity | Working |
| Router reboot | Temporarily restored connectivity |

These symptoms indicated that the network was not experiencing a complete internet outage.

Instead, the failure appeared to be selective, protocol-dependent and associated with a particular network segment.

## 4. Troubleshooting Methodology

The investigation followed a structured process:

```mermaid
flowchart TD
    A["Identify and reproduce the problem"]
    B["Determine the affected network segments"]
    C["Verify basic network connectivity"]
    D["Validate routing and DNS"]
    E["Inspect firewall and NAT"]
    F["Evaluate system resources"]
    G["Test hardware acceleration"]
    H["Isolate protocol-specific failures"]
    I["Investigate traffic inspection engines"]
    J["Apply targeted remediation"]
    K["Validate connectivity"]
    L["Monitor and isolate individual features"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K --> L
```

Rather than making multiple unrelated configuration changes, the objective was to develop hypotheses and evaluate them against observable network behavior.

## 5. Phase One: Determine the Failure Domain

The first step was identifying which devices and network segments were affected.

The primary LAN experienced connectivity failures, while both VPN VLANs remained operational.

This observation significantly narrowed the investigation.

Because all three networks shared the same router, physical WAN interface and internet service provider, a complete physical WAN failure became less likely.

However, the main LAN and VPN VLANs utilized different routing and packet-processing paths.

This suggested that the problem could exist within:

- Policy-based routing
- Firewall processing
- NAT
- Traffic inspection
- Hardware acceleration
- Direct WAN routing

### Diagnostic Commands

```bash
ip addr show
ip rule show
ip route show table all
wg show
```

### Findings

The main LAN utilized the primary routing table and exited directly through eth1.

Both VPN VLANs utilized policy-based routing through the WireGuard interface wgc1.

The routing configuration appeared consistent with the intended network architecture.

### Conclusion

The investigation shifted toward components that processed direct WAN traffic differently from WireGuard traffic.

## 6. Phase Two: Verify Basic Network Connectivity

Connectivity tests were performed from affected devices during an active outage.

```bash
ping -c 4 192.168.50.1
ping -c 4 8.8.8.8
ping -c 4 google.com
```

### Results

| Destination | Result |
|---|---|
| Default gateway | Successful |
| External IP address | Successful |
| External hostname | Successful |

Successful gateway communication indicated that basic local network connectivity remained functional.

Successful external ICMP communication demonstrated that at least some traffic could traverse the router and reach the internet.

Successful hostname resolution indicated that DNS was operational for the tested destination.

### Key Networking Lesson

A successful ping does not establish that TCP, UDP, TLS or application-layer communication is working.

Different protocols can be handled differently by firewalls, traffic inspection engines and network infrastructure.

## 7. Phase Three: Investigate DNS

DNS was initially considered a potential cause because DNS failures frequently present as an inability to browse the internet.

### Diagnostic Commands

```bash
nslookup google.com 127.0.0.1

ps | grep -E 'stubby|dnsmasq'

netstat -lnp | grep ':53'

nvram get dnspriv_enable
nvram get dnssec_enable

cat /etc/dnsmasq.conf
cat /tmp/resolv.dnsmasq
```

### Relevant Configuration

```ini
no-resolv
servers-file=/tmp/resolv.dnsmasq
```

Configured upstream DNS servers:

```ini
server=1.1.1.1
server=8.8.8.8
```

DNS-over-TLS and DNSSEC were disabled:

```text
dnspriv_enable=0
dnssec_enable=0
```

DNS Director was also tested in both enabled and disabled configurations.

### Findings

- DNS resolution remained functional during the outage.
- The absence of the Stubby DNS-over-TLS process was consistent with the router's configuration.
- The upstream DNS configuration appeared valid.
- DNS Director did not explain the selective TCP connectivity failure.

### Conclusion

DNS was deprioritized as the primary cause.

## 8. Phase Four: Analyze Firewall and NAT Processing

The next step was determining whether legitimate traffic was being blocked by the router's firewall or incorrectly translated by NAT.

### Diagnostic Commands

```bash
iptables -L FORWARD -n -v --line-numbers

iptables -t nat -L -n -v --line-numbers

iptables -t mangle -L -n -v --line-numbers

cat /proc/sys/net/ipv4/ip_forward

cat /jffs/scripts/firewall-start
```

### Linux Packet Processing

```mermaid
flowchart TD
    A["Incoming LAN Packet"]
    B["PREROUTING"]
    C["Routing Decision"]
    D["FORWARD"]
    E["POSTROUTING"]
    F["Outgoing WAN Packet"]

    A --> B --> C --> D --> E --> F

    B -.- G["Destination NAT / Packet Marking"]
    D -.- H["Firewall Filtering"]
    E -.- I["Source NAT / MASQUERADE"]
```

This is a simplified representation of the standard Linux forwarding path. Proprietary inspection modules and hardware acceleration can introduce additional processing.

### Findings

- IPv4 forwarding was enabled.
- Main LAN traffic matched the expected forwarding rules.
- WAN MASQUERADE rules were present and receiving traffic.
- No visible general-purpose firewall rule explained the widespread TCP failures.
- Custom firewall rules were limited to specific internal monitoring and application access requirements.

### Conclusion

The visible firewall and NAT configuration did not provide evidence of the observed failure.

However, this did not eliminate proprietary kernel modules capable of inspecting traffic outside the ordinary iptables rules.

## 9. Phase Five: Evaluate Resource Exhaustion

Because rebooting temporarily restored connectivity, resource exhaustion and stale connection state were considered possible explanations.

### Connection Tracking Diagnostics

```bash
cat /proc/sys/net/netfilter/nf_conntrack_count

cat /proc/sys/net/netfilter/nf_conntrack_max

dmesg | grep -Ei 'conntrack|table full|dropping packet'
```

### Results

| Metric | Observed value |
|---|---:|
| Active conntrack entries | 1,385 |
| Maximum conntrack entries | 300,000 |
| Connection tracking utilization | 0.46% |

The Linux connection tracking table was nowhere near its configured capacity.

### Additional System Diagnostics

```bash
free
uptime
top -b -n 1 | head -30

ip -s link show dev eth1
ip -s link show dev br0
```

### Results

| Resource | Observed condition |
|---|---|
| CPU idle | Approximately 93% |
| Free memory | Approximately 3 GB |
| WAN receive errors | Zero |
| LAN bridge receive errors | Zero |
| Linux conntrack exhaustion | No evidence |

### Conclusion

There was no evidence of general CPU, memory or Linux connection tracking exhaustion in the collected snapshots.

An important distinction is that proprietary traffic inspection engines may maintain independent connection tables and internal state that are not represented by Linux conntrack statistics.

## 10. Phase Six: Investigate Hardware Acceleration

The router's kernel logs contained Broadcom packet-processing errors.

```text
ERR: __rdpa_cpu_send_pbuf#1502:
can't map DS port/queue 8/0 P0 to RDD. rc=-5
```

Another flow-related error was observed:

```text
blog_get_dstentry_by_id:dstid[783] match fails entry.dstid[911]
```

Because direct WAN traffic and WireGuard traffic may have different hardware offload eligibility, hardware acceleration became a potential suspect.

### Diagnostic Commands

```bash
fc status
runner status
```

Hardware acceleration was enabled.

### Controlled Test

Runner and Flow Cache were temporarily disabled.

```bash
runner disable
fc disable
```

### Result

The connectivity problem persisted.

### Conclusion

Disabling hardware acceleration alone did not resolve the issue.

This weakened the hypothesis that hardware acceleration was independently responsible, although an interaction with other packet-processing components remained possible.

## 11. Phase Seven: Isolate the Failing Protocol

This phase represented the major turning point in the investigation.

Since ICMP and DNS were functional, the next step was testing TCP connectivity independently of web browsers and TLS.

Netcat was used to test TCP port 443 from an affected Linux laptop.

### Test A: Known Reachable Destination

```bash
nc -zv 8.8.8.8 443
```

Result:

```text
Connection to 8.8.8.8 443 port [tcp/https] succeeded!
```

### Test B: Google HTTPS Destination

```bash
nc -zv google.com 443
```

Result:

```text
nc: connect to google.com (142.250.189.142)
port 443 (tcp) failed: Connection timed out
```

### TCP Handshake Analysis

A normal TCP connection requires a three-way handshake.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant S as Remote Server

    C->>R: SYN
    R->>S: SYN
    S->>R: SYN-ACK
    R->>C: SYN-ACK
    C->>R: ACK
    R->>S: ACK

    Note over C,S: TCP connection established
    C->>S: TLS Client Hello
    S->>C: TLS Server Hello
```

Netcat's zero-I/O connection test does not require TLS negotiation or HTTP communication.

The observed timeout therefore indicated that TCP connection establishment was failing before the application-layer exchange could begin.

### Findings

- DNS successfully resolved the destination.
- External IP connectivity was available.
- TCP port 443 was reachable on some destinations.
- TCP port 443 timed out on other destinations.
- The failure occurred before TLS negotiation.

### Conclusion

The problem was isolated to selective TCP connection establishment rather than a complete routing failure, DNS failure or browser-specific issue.

Without simultaneous packet captures, the exact location of the missing or dropped handshake packet remained unknown.

## 12. Phase Eight: Investigate Traffic Inspection Engines

With conventional networking components largely deprioritized, attention shifted toward proprietary packet inspection and traffic classification infrastructure.

### Process Analysis

```bash
top -b -n 1 | head -30
```

A running process named ark_service was identified:

```text
ark_service --ini-file /tmp/ark/ark.ini
--sock-file /tmp/gar/ark.sock
--wan-devs eth1 --lan-devs br0 -d
```

The significant discovery was the explicit association with:

- WAN interface: eth1
- LAN interface: br0

These were the same interfaces associated with the affected direct WAN traffic path.

The unaffected VLANs utilized separate bridges and WireGuard policy routing.

### ARK Configuration Analysis

```bash
cat /tmp/ark/ark.ini
```

Relevant configuration excerpts:

```ini
wan=eth1
lan=br0
hwwan=eth1
hwlan=br0

upstream_port=eth1
downstream_port=br0

qos=y
qoe=y
iam=y

qoe_profile=ai
qos_mode=ai

max_conn_count=20000
max_connection_entries=20000
max_db_entries=20000
max_db_size=5MB
```

Authentication credentials and unrelated configuration values have been omitted.

### NVRAM Configuration Analysis

```bash
nvram show 2>/dev/null | grep -Ei \
'^(wrs_|bwdpi_|apps_analysis|ark_|qos_|TM_EULA)'
```

Relevant results:

```ini
ark_qoe_enable=1
ark_mals_enable=1
ark_tracker_enable=1
ark_qoe_profile=streaming

ark_hyqos_enable=0
ark_adblock_enable=0
ark_limiter_enable=0

qos_enable=0
apps_analysis=0

wrs_enable=0
wrs_protect_enable=1
wrs_vp_enable=1
```

### Significant Discovery

Although traditional QoS was disabled, several independent ARK traffic inspection and optimization features remained enabled.

| Feature | Configured state |
|---|---|
| Traditional QoS | Disabled |
| AI QoE | Enabled |
| Malicious site blocking | Enabled |
| Tracker blocking | Enabled |
| Two-Way IPS | Enabled |
| Hybrid QoS | Disabled |
| Application analysis | Disabled |

This demonstrated the importance of examining actual runtime processes and configuration rather than assuming that disabling one feature disables every associated subsystem.

## 13. Phase Nine: Kernel Module Analysis

The next step was determining whether the inspection services were operating only in user space or also participating in kernel-level packet processing.

### Diagnostic Command

```bash
lsmod | grep -Ei 'tdts|udb|ark|aqua|gbus|xni|xpi'
```

Relevant loaded modules included:

```text
tdts_udbfw    40960   0
tdts_udb     217088   1 tdts_udbfw
tdts         540672   2 tdts_udbfw,tdts_udb

ark          548864   3 xni,xpi,kmod_logger
aqua          86016   1 ark
gbus          24576   2 ark,aqua
gtools        90112   6 xni,xpi,kmod_logger,ark,aqua,gbus
```

The module dependencies indicated that both ARK and Trend Micro inspection infrastructure were present at the kernel level.

This was significant because kernel-level networking components may influence packet processing beyond the conventional firewall rules examined earlier.

## 14. Phase Ten: System Log Correlation

System logs were examined for inspection-related errors and lifecycle events.

### Diagnostic Command

```bash
grep -Ei 'ark|tdts|udb|bwdpi|wred|dpi' \
/tmp/syslog.log | tail -100
```

### Relevant Findings

Trend Micro reported the following connection-management parameters:

```text
tdts: tcp_conn_max = 8000
tdts: tcp_conn_timeout = 300 sec
```

Unrecognized module parameters were also reported:

```text
tdts_udb: unknown parameter 'qos_wan' ignored
tdts_udb: unknown parameter 'qos_lan' ignored
```

A recurring error appeared during inspection module shutdown:

```text
BWDPI: force to flush flowcache entries

*** ERROR: [udb_shell_mod_exit:682]
Udb static = 0, dynamic = 96

BWDPI: rollback fc
```

The same dynamic counter value appeared repeatedly.

### Independent Connection Management

| Subsystem | Configured connection limit |
|---|---:|
| Linux netfilter conntrack | 300,000 |
| ARK | 20,000 |
| Trend Micro TDTS | 8,000 |

These configured limits raised the possibility of internal connection-state problems that would not appear in standard Linux conntrack diagnostics.

However, actual ARK and TDTS table utilization was not available.

The UDB error occurred during module shutdown, so it cannot independently establish that a memory leak, connection table exhaustion or stale state caused the original outage.

## 15. Hypothesis Development

At this stage, multiple independent observations supported investigating the inspection infrastructure.

| Evidence | Diagnostic significance |
|---|---|
| Only the main LAN was affected | Indicates a segment-specific processing path |
| WireGuard VLANs remained operational | Weakens a complete WAN failure hypothesis |
| ICMP remained functional | Basic IP reachability was available |
| DNS remained functional | Name resolution was not the primary failure |
| Selective TCP connection timeouts | Indicates a transport-layer connectivity problem |
| Reboot temporarily restored service | Suggests a possible state-dependent failure |
| Linux conntrack utilization was low | Weakens general connection tracking exhaustion |
| Hardware acceleration disablement failed | Weakens standalone acceleration hypothesis |
| ARK referenced br0 and eth1 | Correlates with the affected traffic path |
| ARK inspection features were enabled | Establishes relevant configuration |
| Inspection kernel modules were loaded | Establishes runtime presence |
| Recurring UDB shutdown errors | Suggests possible subsystem cleanup issues |

### Working Hypothesis

A malfunction within ARK, Trend Micro DPI/IPS, or their interaction with Broadcom packet processing was interfering with legitimate TCP connections on the main LAN's direct WAN path.

Possible mechanisms included:

- Incorrect traffic classification
- Erroneous security filtering
- Stale internal connection state
- Internal resource exhaustion
- Inspection engine integration defects
- Interactions with accelerated packet processing

These remained hypotheses rather than confirmed internal software defects.

## 16. Remediation

During an active outage, the following features were disabled through the router's supported administrative interface:

- AI QoE
- Malicious site blocking
- Tracker blocking
- Two-Way IPS

The router was not rebooted.

Normal browser connectivity returned following the configuration changes.

### Verify Configuration Changes

```bash
for key in ark_qoe_enable ark_mals_enable ark_tracker_enable
do
    echo "$key=$(nvram get "$key")"
done
```

Result:

```ini
ark_qoe_enable=0
ark_mals_enable=0
ark_tracker_enable=0
```

### Verify Process Termination

```bash
ps | grep -i '[a]rk'
```

Result:

```text
No matching processes
```

### Verify Kernel Module Removal

```bash
ls /sys/module/ark
```

Result:

```text
ls: /sys/module/ark: No such file or directory
```

Additional module inspection:

```bash
lsmod | grep -Ei 'tdts|udb|ark|aqua|gbus|xni|xpi'
```

Result:

```text
aqua     86016   0
gbus     24576   1 aqua
gtools   90112   2 aqua,gbus
```

### Before-and-After Comparison

| Component | Before | After |
|---|---|---|
| ark_service | Running | Stopped |
| ark | Loaded | Unloaded |
| xni | Loaded | Unloaded |
| xpi | Loaded | Unloaded |
| tdts | Loaded | Unloaded |
| tdts_udb | Loaded | Unloaded |
| tdts_udbfw | Loaded | Unloaded |
| aqua | Loaded | Loaded |
| gbus | Loaded | Loaded |
| gtools | Loaded | Loaded |

Both primary inspection engines were removed from the active kernel module configuration.

The standard firewall remained enabled.

## 17. Post-Remediation Validation

Restored browser connectivity alone was not considered sufficient validation.

The previously failing TCP connection was retested from the same affected laptop using the same destination IP address and TCP port.

### TCP Validation

```bash
nc -4 -zvw 5 142.250.189.142 443
```

Result:

```text
Connection to 142.250.189.142 443 port [tcp/https] succeeded!
```

| Test parameter | Before | After |
|---|---|---|
| Source device | Same Linux laptop | Same Linux laptop |
| Destination | 142.250.189.142 | 142.250.189.142 |
| Protocol | TCP | TCP |
| Destination port | 443 | 443 |
| Result | Timeout | Successful |

This eliminated DNS resolution and destination selection as explanations for the difference.

### HTTPS Validation

A separate main LAN system was used to validate the complete HTTPS connection.

```bash
curl -4 -v \
    --connect-timeout 5 \
    --max-time 15 \
    --resolve google.com:443:142.250.189.142 \
    https://google.com/
```

The --resolve option forces curl to use a specific destination IP address while preserving the correct hostname for TLS and HTTP.

Relevant output:

```text
Trying 142.250.189.142:443...

SSL connection using TLSv1.3

SSL certificate verified via OpenSSL.

Established connection to google.com
(142.250.189.142 port 443)

using HTTP/2

HTTP/2 301
location: https://www.google.com/
```

### Validation Results

| Connection stage | Result |
|---|---|
| IPv4 connectivity | Successful |
| TCP connection establishment | Successful |
| TLS 1.3 negotiation | Successful |
| Certificate verification | Successful |
| HTTP/2 negotiation | Successful |
| HTTP response | Successful |

This confirmed end-to-end HTTPS recovery.

## 18. Incident Timeline

The following timeline correlates the inspection subsystem events with the successful connectivity test.

| Local time | Event |
|---|---|
| 21:35:41 | ARK successfully initialized |
| 21:48:52 | BWDPI Flow Cache flush and UDB shutdown error |
| 21:49:36 | Repeated UDB shutdown error |
| 23:24:22 | ARK restart requested through web interface |
| 23:24:48 | Additional UDB shutdown error |
| 23:25–23:28 | Multiple inspection subsystem restarts |
| 23:29:39 | Final observed ARK module removal |
| 23:30:18 | BWDPI Flow Cache flush |
| 23:37:36 | Successful HTTPS validation |

The timeline supports a relationship between the inspection subsystem shutdown and connectivity recovery.

It does not independently establish which feature or internal mechanism caused the original failure.

## 19. Root Cause Analysis

### Confirmed Findings

- The failure affected the primary LAN's direct WAN traffic path.
- Basic IP connectivity and DNS resolution remained functional.
- Selected TCP connections failed during connection establishment.
- Conventional firewall and NAT inspection did not reveal a corresponding general blocking rule.
- General system resource exhaustion was not observed.
- Disabling hardware acceleration alone did not resolve the problem.
- Disabling the four inspection features restored connectivity.
- Both primary inspection engines were unloaded.
- The previously failing TCP destination became reachable.

### Root Cause Assessment

The ARK and Trend Micro inspection infrastructure is strongly implicated in the incident.

ARK was particularly suspicious because its configuration explicitly referenced the affected LAN and WAN interfaces.

However, the exact defective component remains unconfirmed because multiple inspection features were disabled together and associated forwarding state was flushed.

### Hypothesis Evaluation

| Potential cause | Final assessment |
|---|---|
| Complete ISP outage | Unlikely |
| DNS failure | Unlikely |
| DHCP failure | Unlikely |
| General routing failure | Unlikely |
| General NAT failure | Unlikely |
| Linux conntrack exhaustion | No supporting evidence |
| CPU or memory exhaustion | No supporting evidence |
| Standalone hardware acceleration failure | Less likely after testing |
| ARK inspection malfunction | Strongly suspected |
| Trend Micro DPI/IPS malfunction | Strongly suspected |
| Inspection subsystem interaction | Strongly suspected |
| Internal connection table exhaustion | Possible but unverified |

### Investigation Status

- **Service restoration:** Verified
- **Mitigation:** Successful
- **Suspected failure domain:** Traffic inspection infrastructure
- **Exact software defect:** Not confirmed
- **Long-term stability:** Requires continued monitoring

## 20. Proposed Packet Capture Analysis

If the issue recurs, simultaneous packet captures on the LAN and WAN interfaces would provide additional evidence about where TCP connection establishment fails.

### LAN Capture

```bash
tcpdump -ni br0 -tttt -vv \
'host 142.250.189.142 and tcp port 443'
```

### WAN Capture

```bash
tcpdump -ni eth1 -tttt -vv \
'host 142.250.189.142 and tcp port 443'
```

### Generate Test Traffic

```bash
nc -4 -zvw 10 142.250.189.142 443
```

### Interpretation Matrix

| LAN capture | WAN capture | Potential interpretation |
|---|---|---|
| SYN observed | No outgoing SYN | Router-side forwarding or inspection problem |
| SYN observed | Outgoing SYN, no reply | Upstream, destination or NAT-related problem |
| SYN observed | SYN-ACK received, not forwarded to LAN | Router-side return-path processing problem |
| SYN and SYN-ACK observed | Corresponding packets observed | Investigate client-side processing or final handshake stage |

Hardware acceleration can affect packet capture visibility and must be considered when interpreting missing packets.

These captures are proposed follow-up diagnostics and were not performed during the original failure.

## 21. Continuous Connectivity Monitoring

A lightweight Bash monitoring script can help detect recurrence and distinguish basic IP reachability from TCP and HTTPS failures.

The following is an example monitoring script designed for a Linux system connected to the affected LAN.

```bash
#!/usr/bin/env bash

LOG_FILE="$HOME/internet-monitor.log"

while true; do
    echo "===== $(date '+%F %T') ====="

    # Test local and external ICMP connectivity.
    for host in 192.168.50.1 1.1.1.1; do
        if ping -c 1 -W 2 "$host" >/dev/null 2>&1; then
            echo "PING $host: OK"
        else
            echo "PING $host: FAILED"
        fi
    done

    # Test TCP connection establishment.
    for host in 8.8.8.8 142.250.189.142; do
        if nc -4 -z -w 5 "$host" 443 2>/dev/null; then
            echo "TCP $host:443 OK"
        else
            echo "TCP $host:443 FAILED"
        fi
    done

    # Test HTTPS and record connection timing.
    curl -4 -sS -o /dev/null \
        --connect-timeout 5 \
        --max-time 15 \
        -w 'HTTPS: %{http_code} TCP: %{time_connect}s TLS: %{time_appconnect}s\n' \
        https://google.com/

    echo
    sleep 30

done 2>&1 | tee -a "$LOG_FILE"
```

### Dependencies

- Bash
- ping
- Netcat
- curl
- tee

### Example Healthy Output

```text
===== YYYY-MM-DD HH:MM:SS =====
PING 192.168.50.1: OK
PING 1.1.1.1: OK
TCP 8.8.8.8:443 OK
TCP 142.250.189.142:443 OK
HTTPS: 301 TCP: 0.025s TLS: 0.051s
```

### Example Degraded Output

```text
===== YYYY-MM-DD HH:MM:SS =====
PING 192.168.50.1: OK
PING 1.1.1.1: OK
TCP 8.8.8.8:443 OK
TCP 142.250.189.142:443 FAILED
HTTPS: 000 TCP: 0.000s TLS: 0.000s
```

These are illustrative monitoring outputs, not recorded production measurements.

Monitoring a fixed destination provides consistency, while hostname-based HTTPS testing accounts for changing public service IP addresses.

For production monitoring, multiple independent external destinations should be used to reduce false positives.

## 22. Controlled Feature Isolation Plan

To identify the specific defective feature, the next phase would involve establishing a stable baseline and reintroducing one feature at a time.

| Experiment | AI QoE | Malicious blocking | Tracker blocking | Two-Way IPS |
|---|---|---|---|---|
| Baseline | Off | Off | Off | Off |
| Test 1 | Off | Off | Off | On |
| Test 2 | Off | On | Off | Off |
| Test 3 | Off | Off | On | Off |
| Test 4 | On | Off | Off | Off |

Each test should run longer than the typical interval required for the original failure to occur.

If all features operate normally in isolation, combinations can be tested to identify potential subsystem interactions.

These experiments should be performed during an appropriate maintenance window because they may deliberately reproduce the outage.

Disabling security inspection also reduces some protection capabilities, so the standard firewall should remain enabled throughout testing.

## 23. Lessons Learned

### Establish the failure domain before changing configurations

Identifying which network segments were affected significantly reduced the number of plausible causes.

### Successful ping does not mean the network is healthy

ICMP, TCP, UDP, DNS, TLS and HTTP must be evaluated independently when diagnosing partial connectivity failures.

### Verify actual runtime state

A disabled QoS setting did not mean all traffic optimization and inspection engines were disabled.

Processes, kernel modules and runtime configuration provided a more complete understanding of the router's operational state.

### Standard diagnostics have limitations

Healthy Linux connection tracking statistics do not establish that proprietary connection-management systems are healthy.

Similarly, ordinary firewall rules may not expose every packet-processing decision.

### Correlation is not causation

Kernel errors were useful investigative clues, but they were not treated as definitive proof of the underlying defect.

### Negative test results are valuable

Disabling hardware acceleration without resolving the issue helped narrow the investigation.

### Validate remediation using reproducible tests

Retesting the same source device, destination IP address, protocol and destination port provided stronger evidence than simply confirming that a website loaded.

### Distinguish mitigation from root cause

Restoring service is an important operational achievement, but identifying the precise underlying defect requires additional controlled testing.

## 24. Tools and Technologies

| Tool | Purpose |
|---|---|
| ping | ICMP connectivity testing |
| nslookup | DNS resolution testing |
| nc / Netcat | TCP connection testing |
| curl | TLS and HTTP diagnostics |
| ip | Interface and routing analysis |
| iptables | Firewall and NAT inspection |
| wg | WireGuard diagnostics |
| netstat | Network listener inspection |
| ps | Process analysis |
| top | Resource and process monitoring |
| free | Memory utilization |
| lsmod | Kernel module inspection |
| dmesg | Kernel log analysis |
| grep | Diagnostic output filtering |
| nvram | Embedded router configuration inspection |
| tcpdump | Proposed packet-level analysis |
| Bash | Automated connectivity monitoring |
| Mermaid | Network architecture and workflow documentation |

## 25. Conclusion

This investigation demonstrates how a structured network troubleshooting methodology can isolate complex connectivity problems even when conventional routing, DNS, firewall and resource diagnostics appear normal.

The most important breakthrough was identifying that the failure occurred during selected TCP connection attempts rather than assuming a complete internet outage.

By correlating the affected network segment with the ARK runtime configuration, examining loaded kernel modules, analyzing system logs and validating a targeted intervention, the investigation identified the router's traffic inspection infrastructure as the probable failure domain.

Normal connectivity was restored without rebooting the router, resetting its configuration or redesigning the network.

Although the precise proprietary software defect remains unconfirmed, the investigation demonstrates practical skills in Linux networking, protocol analysis, network security, incident response and evidence-based troubleshooting.

---

**Keywords:** Network Engineering, Network Troubleshooting, TCP/IP, Linux, ASUSWRT-Merlin, WireGuard, VLAN, DPI, IPS, ARK, Trend Micro, Netfilter, iptables, NAT, DNS, TCP Handshake, Root Cause Analysis, Incident Management, Network Security.
