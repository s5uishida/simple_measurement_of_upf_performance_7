# Simple Measurement of UPF Performance 7
This describes simple performance measurements of several open source UPFs by using [PacketRusher](https://github.com/HewlettPackard/PacketRusher) as the performance measurement tool.
This was measured on the VMs on Proxmox VE.
For other measurement results, please see [Performance Measurement](https://github.com/s5uishida/sample_config_misc_for_mobile_network#performance_measurement).
PacketRusher is also featured on [HPE Developer Blog](https://developer.hpe.com/blog/open-sourcing-packetrusher-a-5g-core-performance-tester/).

**Note. Performance measurement results are highly dependent on the measurement conditions. These results are only examples of results under certain measurement conditions.
And this is a very simple measurement, and according to [this comment](https://github.com/open5gs/open5gs/discussions/1780#discussioncomment-10853290), it doesn't seem to make much sense to measure between VMs. I hope it will serve as a reference for a simple configuration when measuring on real devices.**

---

### [Sample Configurations and Miscellaneous for Mobile Network](https://github.com/s5uishida/sample_config_misc_for_mobile_network)

---

<a id="toc"></a>

## Table of Contents

- [Simple Overview of UPF Performance Measurements](#overview)
- [Changes in configuration files of Open5GS, UPFs and PacketRusher](#changes)
  - [Changes in configuration files of Open5GS 5GC C-Plane](#changes_cp_open5gs)
  - [Changes in configuration files of UPFs](#changes_up)
    - [a-1. Changes in configuration files of Open5GS 5GC UPF (TUN)](#changes_up_a1)
    - [a-2. Changes in configuration files of Open5GS 5GC UPF (TAP)](#changes_up_a2)
    - [b. Changes in configuration files of free5GC 5GC UPF](#changes_up_b)
    - [c. Changes in configuration files of UPG-VPP](#changes_up_c)
    - [d. Changes in configuration files of eUPF](#changes_up_d)
    - [e-1. Changes in configuration files of OAI-CN5G-UPF (Simple Switch)](#changes_up_e1)
    - [e-2. Changes in configuration files of OAI-CN5G-UPF (eBPF/XDP)](#changes_up_e2)
  - [Changes in configuration files of PacketRusher](#changes_pr)
- [Network settings of PacketRusher, UPFs and Data Network Gateway](#network_settings)
  - [Network settings of PacketRusher](#network_settings_pr)
  - [a-1. Network settings of Open5GS 5GC UPF (TUN)](#network_settings_up_a1)
  - [a-2. Network settings of Open5GS 5GC UPF (TAP)](#network_settings_up_a2)
  - [b. Network settings of free5GC 5GC UPF](#network_settings_up_b)
  - [c. Network settings of UPG-VPP](#network_settings_up_c)
  - [d. Network settings of eUPF](#network_settings_up_d)
  - [e-1. Network settings of OAI-CN5G-UPF (Simple Switch)](#network_settings_up_e1)
  - [e-2. Network settings of OAI-CN5G-UPF (eBPF/XDP)](#network_settings_up_e2)
  - [Network settings of Data Network Gateway](#network_settings_dn)
- [Build Open5GS, UPFs and PacketRusher](#build)
- [Run Open5GS and UPFs](#run)
  - [Run UPFs](#run_up)
    - [a-1. Run Open5GS 5GC UPF (TUN)](#run_up_a1)
    - [a-2. Run Open5GS 5GC UPF (TAP)](#run_up_a2)
    - [b. Run free5GC 5GC UPF](#run_up_b)
    - [c. Run UPG-VPP](#run_up_c)
    - [d. Run eUPF](#run_up_d)
    - [e-1. Run OAI-CN5G-UPF (Simple Switch)](#run_up_e1)
    - [e-2. Run OAI-CN5G-UPF (eBPF/XDP)](#run_up_e2)
  - [Run Open5GS 5GC C-Plane](#run_cp_open5gs)
- [Measure using PacketRusher](#measure)
  - [Run PacketRusher on VM2](#run_packet_rusher)
  - [Run iPerf3 server on Data Network Gateway (VM-DN)](#run_iperf3_server)
  - [Try ping and iPerf3 client on VM2](#try_ping_iperf3)
- [Results](#results)
  - [Summary](#summary)
  - [Performance of N6 interface only](#n6_performance)
- [Changelog (summary)](#changelog)

---

<a id="overview"></a>

## Simple Overview of UPF Performance Measurements

Using Open5GS for 5GC, I will easily measure the performance of several open source UPFs with PacketRusher.
**Note that this configuration is implemented with Proxmox VE VMs.**

The following minimum configuration was set as a condition.
- Only one each for C-Plane, U-Plane(UPF) and RAN&UE(performance measurement tool).

The built simulation environment is as follows.

<img src="./images/network-overview.png" title="./images/network-overview.png" width=1000px></img>

The 5GC / RAN&UE used are as follows.

- 5GC - Open5GS v2.8.0 (2026.12.27) - https://github.com/open5gs/open5gs  
- RAN&UE - PacketRusher v2.0.0 (2026.10.07) - https://github.com/HewlettPackard/PacketRusher  
  (RAN) - gtp5g v0.10.3 (2026.11.30) - https://github.com/free5gc/gtp5g

The UPFs used are as follows.

- Open5GS v2.8.0 (2026.12.27) - https://github.com/open5gs/open5gs
- free5GC UPF (go-upf) v1.4.0 (2026.12.24) - https://github.com/free5gc/go-upf  
  gtp5g v0.10.3 (2026.11.30) - https://github.com/free5gc/gtp5g
- UPG-VPP v1.13.0 (2024.03.25) - https://github.com/travelping/upg-vpp
- eUPF v0.7.2 (2026.10.30) - https://github.com/edgecomllc/eupf
- OAI-CN5G-UPF v2.2.2 (2026.12.21) - https://github.com/openairinterface/oai-cn5g-upf

Each VMs are as follows.
| VM | SW & Role | IP address | OS | CPU | Mem | HDD |
| --- | --- | --- | --- | --- | --- | --- |
| VM1 | Open5GS 5GC C-Plane | 192.168.0.111/24 | Ubuntu 26.04 | 1 | 2GB | 20GB |
| **VM-UP** | **each UPF U-Plane**  | **192.168.0.151/24** | **Ubuntu 24.04<br>or 26.04** | **2** | **8GB** | **10GB** |
| VM-DN | Data Network Gateway  | 192.168.0.152/24 | Ubuntu 26.04 | 2 | 2GB | 10GB |
| VM2 | PacketRusher RAN&UE | 192.168.0.131/24 | Ubuntu 26.04 | 2 | 2GB | 10GB |

**Each VM-UP(UPFs) are as follows.**
| # | SW / *packet processing* | Date | Commit | OS |
| --- | --- | --- | --- | --- |
| a | Open5GS UPF v2.8.0<br>***user space*** | 2026.12.27 | `ea470c9482cce0df3f29db458289590dda70a75e` | Ubuntu 26.04 |
| b | free5GC UPF<br>(go-upf) v1.4.0<br>***kernel module*** | 2026.12.24 | `475e0b8865aa14ac603e5b18a9acadf693c40fe6` | Ubuntu 26.04 |
| c | UPG-VPP v1.13.0<br>***DPDK/VPP*** | 2024.03.25 | `dfdf64000566d35955d7c180720ff66086bd3572` | Ubuntu 24.04 |
| d | eUPF v0.7.2<br>***eBPF/XDP*** | 2026.10.30 | `758ad14f6d350dafc2ff24b8bdcef3114415dfe6` | Ubuntu 26.04 |
| e | OAI-CN5G-UPF v2.2.2<br>***eBPF/XDP*** | 2026.12.21 | `ed7ffc9573946b923feaccac9b81ec759fd9b16c` | Ubuntu 24.04 |

The network interfaces of each VM except VM-UP are as follows.
| VM | Device | Model | Linux Bridge | IP address | Interface |
| --- | --- | --- | --- | --- | --- |
| VM1 | ens18 | VirtIO | vmbr1 | 10.0.0.111/24 | (NAPT NW) |
| | ens19 | VirtIO | mgbr0 | 192.168.0.111/24 | (Mgmt NW) |
| | ens20 | VirtIO | vmbr4 | 192.168.14.111/24 | N4 |
| VM-DN | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~  | ~~10.0.0.152/24~~ | ~~(NAPT NW)~~ ***down*** |
| | ens19 | VirtIO | mgbr0 | 192.168.0.152/24 | (Mgmt NW) |
| | ens20 | VirtIO | vmbr6 | 192.168.16.152/24 | N6 ***(default GW for VM-UP)*** |
| VM2 | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~  | ~~10.0.0.131/24~~ | ~~(NAPT NW)~~ ***down*** |
| | ens19 | VirtIO | mgbr0 | 192.168.0.131/24 | (Mgmt NW) |
| | ens20 | VirtIO | vmbr3 | 192.168.13.131/24 | N3 |

**The network interfaces of each VM-DUT(UPFs) are as follows.**
| # | SW | Device | Model | Linux Bridge | IP address | Interface |
| --- | --- | --- | --- | --- | --- | --- |
| a | Open5GS UPF | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 |
| b | free5GC UPF<br>(go-upf) | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 |
| c | UPG-VPP | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 ***(Under DPDK by vfio-pci)*** |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 ***(Under DPDK by vfio-pci)*** |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 ***(Under DPDK by vfio-pci)*** |
| d | eUPF | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 ***(XDP)*** |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 ***(XDP)*** |
| e | OAI-CN5G-UPF | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 ***(XDP)*** |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 ***(XDP)*** |

Linux Bridges of Proxmox VE are as follows.
| Linux Bridge | Network CIDR | Interface |
| --- | --- | --- |
| vmbr1 | 10.0.0.0/24 | NAPT NW |
| mgbr0 | 192.168.0.0/24 | Mgmt NW |
| vmbr3 | 192.168.13.0/24 | N3 |
| vmbr4 | 192.168.14.0/24 | N4 |
| vmbr6 | 192.168.16.0/24 | N6 |

The main subscriber Information is as follows.
Please register the subscriber information on WebConsole of Open5GS.
| IMSI | DNN | DN | Key & OPc | S-NSSAI |
| --- | --- | --- | --- | --- |
| 001010000001000 | internet | 10.45.0.0/16 | `Key:465B5CE8B199B49FAA5F0A2EE238A6BC`<br>`OPc:E8ED289DEBA952E4283B54E88E6183CA` | SST:1<br>SD:010203|

<a id="changes"></a>

## Changes in configuration files of Open5GS, UPFs and PacketRusher

Please refer to the following for building Open5GS, UPFs and PacketRusher respectively.
- Open5GS v2.8.0 (2026.12.27) - https://open5gs.org/open5gs/docs/guide/02-building-open5gs-from-sources/
- free5GC UPF (go-upf) v1.4.0 (2026.12.24) - https://free5gc.org/guide/
- UPG-VPP v1.13.0 (2024.03.25) - https://github.com/s5uishida/install_vpp_upf_dpdk
- eUPF v0.7.2 (2026.10.30) - https://github.com/s5uishida/install_eupf
- OAI-CN5G-UPF v2.2.2 (2026.12.21) - https://github.com/s5uishida/install_oai_upf
- PacketRusher v2.0.0 (2026.10.07) - https://github.com/HewlettPackard/PacketRusher/wiki

<a id="changes_cp_open5gs"></a>

### Changes in configuration files of Open5GS 5GC C-Plane

- `open5gs/install/etc/open5gs/amf.yaml`
```diff
--- amf.yaml.orig       2026-12-27 21:14:24.000000000 +0900
+++ amf.yaml    2026-12-05 19:53:23.000000000 +0900
@@ -20,29 +20,30 @@
         - uri: http://127.0.0.200:7777
   ngap:
     server:
-      - address: 127.0.0.5
+      - address: 192.168.0.111
   metrics:
     server:
       - address: 127.0.0.5
         port: 9090
   guami:
     - plmn_id:
-        mcc: 999
-        mnc: 70
+        mcc: 001
+        mnc: 01
       amf_id:
         region: 2
         set: 1
   tai:
     - plmn_id:
-        mcc: 999
-        mnc: 70
+        mcc: 001
+        mnc: 01
       tac: 1
   plmn_support:
     - plmn_id:
-        mcc: 999
-        mnc: 70
+        mcc: 001
+        mnc: 01
       s_nssai:
         - sst: 1
+          sd: 010203
   security:
     integrity_order : [ NIA2, NIA1, NIA0 ]
     ciphering_order : [ NEA0, NEA1, NEA2 ]
```
- `open5gs/install/etc/open5gs/nrf.yaml`
```diff
--- nrf.yaml.orig       2025-01-15 04:12:06.000000000 +0900
+++ nrf.yaml    2025-01-15 04:22:49.000000000 +0900
@@ -11,8 +11,8 @@
 nrf:
   serving:  # 5G roaming requires PLMN in NRF
     - plmn_id:
-        mcc: 999
-        mnc: 70
+        mcc: 001
+        mnc: 01
   sbi:
     server:
       - address: 127.0.0.10
```
- `open5gs/install/etc/open5gs/smf.yaml`
```diff
--- smf.yaml.orig       2025-01-15 04:12:06.000000000 +0900
+++ smf.yaml    2025-01-15 04:26:52.000000000 +0900
@@ -7,6 +7,8 @@
   max:
     ue: 1024  # The number of UE can be increased depending on memory size.
 #    peer: 64
+  parameter:
+    use_upg_vpp: true
 
 smf:
   sbi:
@@ -20,16 +22,14 @@
         - uri: http://127.0.0.200:7777
   pfcp:
     server:
-      - address: 127.0.0.4
+      - address: 192.168.14.111
     client:
       upf:
-        - address: 127.0.0.7
-  gtpc:
-    server:
-      - address: 127.0.0.4
+        - address: 192.168.14.151
+          dnn: internet
   gtpu:
     server:
-      - address: 127.0.0.4
+      - address: 192.168.14.111
   metrics:
     server:
       - address: 127.0.0.4
@@ -37,20 +37,17 @@
   session:
     - subnet: 10.45.0.0/16
       gateway: 10.45.0.1
-    - subnet: 2001:db8:cafe::/48
-      gateway: 2001:db8:cafe::1
+      dnn: internet
   dns:
     - 8.8.8.8
     - 8.8.4.4
-    - 2001:4860:4860::8888
-    - 2001:4860:4860::8844
   mtu: 1400
 #  p-cscf:
 #    - 127.0.0.1
 #    - ::1
 #  ctf:
 #    enabled: auto   # auto(default)|yes|no
-  freeDiameter: /root/open5gs/install/etc/freeDiameter/smf.conf
+#  freeDiameter: /root/open5gs/install/etc/freeDiameter/smf.conf
 
 ################################################################################
 # SMF Info
```

<a id="changes_up"></a>

### Changes in configuration files of UPFs

<a id="changes_up_a1"></a>

#### a-1. Changes in configuration files of Open5GS 5GC UPF (TUN)

- `open5gs/install/etc/open5gs/upf.yaml`
```diff
--- upf.yaml.orig       2024-05-02 19:52:00.000000000 +0900
+++ upf.yaml        2024-05-19 12:38:00.000000000 +0900
@@ -11,18 +11,18 @@
 upf:
   pfcp:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.14.151
     client:
 #      smf:     #  UPF PFCP Client try to associate SMF PFCP Server
 #        - address: 127.0.0.4
   gtpu:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.13.151
   session:
     - subnet: 10.45.0.0/16
       gateway: 10.45.0.1
-    - subnet: 2001:db8:cafe::/48
-      gateway: 2001:db8:cafe::1
+      dnn: internet
+      dev: ogstun
   metrics:
     server:
       - address: 127.0.0.7
```

<a id="changes_up_a2"></a>

#### a-2. Changes in configuration files of Open5GS 5GC UPF (TAP)

- `open5gs/install/etc/open5gs/upf.yaml`
```diff
--- upf.yaml.orig       2024-05-02 19:52:00.000000000 +0900
+++ upf.yaml        2024-09-23 14:00:20.724467385 +0900
@@ -11,18 +11,18 @@
 upf:
   pfcp:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.14.151
     client:
 #      smf:     #  UPF PFCP Client try to associate SMF PFCP Server
 #        - address: 127.0.0.4
   gtpu:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.13.151
   session:
     - subnet: 10.45.0.0/16
       gateway: 10.45.0.1
-    - subnet: 2001:db8:cafe::/48
-      gateway: 2001:db8:cafe::1
+      dnn: internet
+      dev: ogstap
   metrics:
     server:
       - address: 127.0.0.7
```

<a id="changes_up_b"></a>

#### b. Changes in configuration files of free5GC 5GC UPF

- `go-upf/upfcfg.yaml`
```diff
--- upfcfg.yaml.orig    2024-10-14 04:53:12.341028732 +0900
+++ upfcfg.yaml 2024-10-14 06:11:36.636303534 +0900
@@ -4,8 +4,8 @@
 # PFCP Configuration
 # The listen IP and nodeID of the N4 interface on this UPF (Can't set to 0.0.0.0)
 pfcp:
-  addr: 127.0.0.8   # IP addr for listening
-  nodeID: 127.0.0.8 # External IP or FQDN can be reached
+  addr: 192.168.14.151   # IP addr for listening
+  nodeID: 192.168.14.151 # External IP or FQDN can be reached
   retransTimeout: 1s # retransmission timeout
   maxRetrans: 3 # the max number of retransmission
 
@@ -18,7 +18,7 @@
   # If you bind to a specific IP, ensure SMF uses the same IP in its N3 configuration.
   # If you bind to all (0.0.0.0), SMF can use any of the available UPF IPs, but do not use 0.0.0.0 in SMF.
   ifList:
-    - addr: 127.0.0.8
+    - addr: 192.168.13.151
       type: N3
       # name: upf.5gc.nctu.me
       # ifname: gtpif
@@ -28,9 +28,7 @@
 # List of Data Network Names (DNN) supported by this UPF.
 dnnList:
   - dnn: internet # Data Network Name
-    cidr: 10.60.0.0/16 # Classless Inter-Domain Routing for assigned IPv4 pool of UE
-  - dnn: internet # Data Network Name
-    cidr: 10.61.0.0/16 # Classless Inter-Domain Routing for assigned IPv4 pool of UE
+    cidr: 10.45.0.0/16 # Classless Inter-Domain Routing for assigned IPv4 pool of UE
     # natifname: eth0
 
 # Logging Configuration
```

<a id="changes_up_c"></a>

#### c. Changes in configuration files of UPG-VPP

See [here](https://github.com/s5uishida/install_vpp_upf_dpdk#conf) for the original files.

- `upg-vpp/startup.conf`  
There is no change.

- `upg-vpp/init.conf`  
There is no change.

<a id="changes_up_d"></a>

#### d. Changes in configuration files of eUPF

See [here](https://github.com/s5uishida/install_eupf#create-configuration-file) for the original file.

- `eupf/config.yml`  
There is no change.

<a id="changes_up_e1"></a>

#### e-1. Changes in configuration files of OAI-CN5G-UPF (Simple Switch)

See [here](https://github.com/s5uishida/install_oai_upf#conf) for the original file.
And change this `config.yaml` to apply [Simple Switch mode](https://github.com/s5uishida/install_oai_upf#ss_conf).
Additionally, to prevent performance degradation, change the log level like [this](https://github.com/s5uishida/install_oai_upf#performance).

- `openair-upf/config.yaml`

<a id="changes_up_e2"></a>

#### e-2. Changes in configuration files of OAI-CN5G-UPF (eBPF/XDP)

See [here](https://github.com/s5uishida/install_oai_upf#conf) for the original file.

- `openair-upf/config.yaml`  
There is no change.

<a id="changes_pr"></a>

### Changes in configuration files of PacketRusher

- `PacketRusher/config/config.yml`
```diff
--- config.yml.orig     2026-10-06 20:54:24.000000000 +0900
+++ config.yml  2026-10-06 21:02:33.000000000 +0900
@@ -2,18 +2,18 @@
 gnodeb:
   # IP Address on the N2 Interface (e.g. used between the gNodeB and the AMF)
   controlif:
-    ip: "127.0.0.1"
+    ip: "192.168.0.131"
     port: 9487
 
   # IP Address on the N3 Interface (e.g. used between the gNodeB and the UPF)
   dataif:
-    ip: "127.0.0.1"
+    ip: "192.168.13.131"
     port: 2152
 
   # gNodeB's Identity
   plmnlist:
-    mcc: "208"
-    mnc: "93"
+    mcc: "001"
+    mnc: "01"
     tac: "000001"
     # gNB ID width in bits (22-32); cellid fills the rest of the 36-bit NR cell identity.
     gnbidlength: 24
@@ -23,7 +23,7 @@
   # gNodeB's Supported Slices
   slicesupportlist:
     sst: "01"
-    sd: "000001" # optional, can be removed if not used
+    sd: "010203" # optional, can be removed if not used
 
 # PacketRusher Simulated UE Configuration
 ue:
@@ -32,9 +32,9 @@
   # In 5G, the SUPI of the UE will be "imsi-<mcc><mnc><msin>""
   # With default configuration, SUPI will be imsi-208930000000120
   hplmn:
-    mcc: "208"
-    mnc: "93"
-  msin: "0000000120"
+    mcc: "001"
+    mnc: "01"
+  msin: "0000001000"
 
   # In 5G, the UE's identity to the AMF as a SUCI (Subscription Concealed Identifier)
   #
@@ -63,8 +63,8 @@
   tunnelmtu: 0
 
   # UE's SIM credentials
-  key: "00112233445566778899AABBCCDDEEFF"
-  opc: "00112233445566778899AABBCCDDEEFF"
+  key: "465B5CE8B199B49FAA5F0A2EE238A6BC"
+  opc: "E8ED289DEBA952E4283B54E88E6183CA"
   amf: "8000"
   sqn: "00000000"
 
@@ -73,7 +73,7 @@
   # in the following slice
   snssai:
     sst: "01"
-    sd: "000001" # optional, can be removed if not used
+    sd: "010203" # optional, can be removed if not used
 
   # The UE's security capabilities that will be advertised to the AMF
   integrity:
@@ -91,7 +91,7 @@
 
 # List of AMF that PacketRusher will try to connect to
 amfif:
-  - ip: "127.0.0.1"
+  - ip: "192.168.0.111"
     port: 38412
 logs:
   level: 4
```

<a id="network_settings"></a>

## Network settings of PacketRusher, UPFs and Data Network Gateway

<a id="network_settings_pr"></a>

### Network settings of PacketRusher

Down the interface `ens18` of the VM2 to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_up_a1"></a>

### a-1. Network settings of Open5GS 5GC UPF (TUN)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-UP to delete default GW.
```
# ip link set dev ens18 down
```
Then, configure the TUNnel interface.
```
# ip tuntap add name ogstun mode tun
# ip addr add 10.45.0.1/16 dev ogstun
# ip link set ogstun up
```

<a id="network_settings_up_a2"></a>

### a-2. Network settings of Open5GS 5GC UPF (TAP)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-UP to delete default GW.
```
# ip link set dev ens18 down
```
Then, configure the TAP interface.
```
# ip tuntap add name ogstap mode tap
# ip addr add 10.45.0.1/16 dev ogstap
# ip link set ogstap up
```

<a id="network_settings_up_b"></a>

### b. Network settings of free5GC 5GC UPF

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-UP to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_up_c"></a>

### c. Network settings of UPG-VPP

See [this](https://github.com/s5uishida/install_vpp_upf_dpdk#setup_up).

<a id="network_settings_up_d"></a>

### d. Network settings of eUPF

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-UP to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_up_e1"></a>

### e-1. Network settings of OAI-CN5G-UPF (Simple Switch)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_up_e2"></a>

### e-2. Network settings of OAI-CN5G-UPF (eBPF/XDP)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_dn"></a>

### Network settings of Data Network Gateway

First, down the interface `ens18` of the VM-DN to delete default GW.
```
# ip link set dev ens18 down
```
Next, configure routing to N6 IP address of UPF.
```
# ip route add 10.45.0.0/16 via 192.168.16.151 dev ens20
```

<a id="build"></a>

## Build Open5GS, UPFs and PacketRusher

Please refer to the following for building Open5GS, UPFs and PacketRusher respectively.
- Open5GS v2.8.0 (2026.12.27) - https://github.com/s5uishida/install_open5gs_upf
- free5GC UPF (go-upf) v1.4.0 (2026.12.24) - https://github.com/s5uishida/install_goupf
- UPG-VPP v1.13.0 (2024.03.25) - https://github.com/s5uishida/install_vpp_upf_dpdk
- eUPF v0.7.2 (2026.10.30) - https://github.com/s5uishida/install_eupf
- OAI-CN5G-UPF v2.2.2 (2026.12.21) - https://github.com/s5uishida/install_oai_upf
- PacketRusher v2.0.0 (2026.10.07) - https://github.com/HewlettPackard/PacketRusher/wiki

Install MongoDB on Open5GS C-Plane machine.
[MongoDB Compass](https://www.mongodb.com/products/compass) is a convenient tool to look at the MongoDB database.

<a id="run"></a>

## Run Open5GS and UPFs

First run each UPF, then each 5GC.
Each UPF uses the same IP address, so start only the UPF you want to measure.

<a id="run_up"></a>

### Run UPFs

<a id="run_up_a1"></a>

#### a-1. Run Open5GS 5GC UPF (TUN)

Please use the configuration files changed for TUN interface.
```
# cd open5gs
# ./install/bin/open5gs-upfd
```

<a id="run_up_a2"></a>

#### a-2. Run Open5GS 5GC UPF (TAP)

Please use the configuration files changed for TAP interface.
```
# cd open5gs
# ./install/bin/open5gs-upfd
```

<a id="run_up_b"></a>

#### b. Run free5GC 5GC UPF

```
# cd go-upf
# ./upf -c upfcfg.yaml
```

<a id="run_up_c"></a>

#### c. Run UPG-VPP

See [this](https://github.com/s5uishida/install_vpp_upf_dpdk#run).

<a id="run_up_d"></a>

#### d. Run eUPF

See [this](https://github.com/s5uishida/install_eupf#run).

<a id="run_up_e1"></a>

#### e-1. Run OAI-CN5G-UPF (Simple Switch)

See [this](https://github.com/s5uishida/install_oai_upf#run).

<a id="run_up_e2"></a>

#### e-2. Run OAI-CN5G-UPF (eBPF/XDP)

See [this](https://github.com/s5uishida/install_oai_upf#run).

<a id="run_cp_open5gs"></a>

### Run Open5GS 5GC C-Plane

```
./install/bin/open5gs-nrfd &
sleep 2
./install/bin/open5gs-scpd &
sleep 2
./install/bin/open5gs-amfd &
sleep 2
./install/bin/open5gs-smfd &
./install/bin/open5gs-ausfd &
./install/bin/open5gs-udmd &
./install/bin/open5gs-udrd &
./install/bin/open5gs-pcfd &
./install/bin/open5gs-nssfd &
./install/bin/open5gs-bsfd &
./install/bin/open5gs-eird &
```

<a id="measure"></a>

## Measure using PacketRusher

This time, I will measure only one connection by one UE.
First, run PacketRusher to establish a connection that will be used to measure performance. Then, start the iperf3 server on the Data Network Gateway.

<a id="run_packet_rusher"></a>

### Run PacketRusher on VM2

Establish a connection for one UE.
In this measurement, I use an approach that relies on a Linux kernel module `gtp5g` for GTP-U packet processing.

```
# cd PacketRusher
# ./packetrusher --config config/config.yml --tunnel-backend gtp5g ue
2026-12-29T13:50:32.085+0900    info    Loaded config at: config/config.yml
2026-12-29T13:50:32.085+0900    info    [TESTER] Using the gtp5g tunnel backend
2026-12-29T13:50:32.085+0900    info    PacketRusher version v0.0.0-20261008212308-78360917e6f7
2026-12-29T13:50:32.085+0900    info    ---------------------------------------
2026-12-29T13:50:32.085+0900    info    [TESTER] Starting test function: Testing an ue attached with configuration
2026-12-29T13:50:32.085+0900    info    [TESTER][UE] Number of UEs: 1
2026-12-29T13:50:32.085+0900    info    [TESTER][UE] disableTunnel is false
2026-12-29T13:50:32.085+0900    info    [TESTER][GNB] Control interface IP/Port: 192.168.0.131:9487~
2026-12-29T13:50:32.085+0900    info    [TESTER][GNB] Data interface IP/Port: 192.168.13.131:2152
2026-12-29T13:50:32.085+0900    info    [TESTER][AMF] AMF IP/Port: 192.168.0.111:38412
2026-12-29T13:50:32.085+0900    info    ---------------------------------------
2026-12-29T13:50:32.085+0900    info    [GNB] InitGnb called with N2 IP: 192.168.0.131:9487
2026-12-29T13:50:32.085+0900    info    [GNB] Attempting connection with N2 IP: 192.168.0.131:9487
2026-12-29T13:50:32.085+0900    info    [GNB][SCTP] Initializing connection: local=192.168.0.131:9487 remote=192.168.0.111:38412
2026-12-29T13:50:32.085+0900    info    [GNB][SCTP] Attempting SCTP dial...
2026-12-29T13:50:32.086+0900    info    [GNB][SCTP] SCTP connection established successfully
2026-12-29T13:50:32.086+0900    info    [GNB][SCTP] Starting GnbListen goroutine...
2026-12-29T13:50:32.086+0900    info    [GNB] SCTP/NGAP service is running
2026-12-29T13:50:32.086+0900    info    [GNB] Sending NG Setup Request...
2026-12-29T13:50:32.086+0900    info    [GNB] Initiating NG Setup Request
2026-12-29T13:50:32.086+0900    info    [GNB] NG Setup Request sent, waiting for response...
2026-12-29T13:50:32.092+0900    info    [GNB][SCTP] Receive message in 0 stream

2026-12-29T13:50:32.092+0900    info    [GNB][AMF] AMF Name: open5gs-amf0
2026-12-29T13:50:32.092+0900    info    [GNB][AMF] State of AMF: Active
2026-12-29T13:50:32.092+0900    info    [GNB][AMF] Capacity of AMF: 255
2026-12-29T13:50:32.092+0900    info    [GNB][AMF] PLMNs Identities Supported by AMF -- mcc: 001 mnc:01
2026-12-29T13:50:32.092+0900    info    [GNB][AMF] List of AMF slices Supported by AMF -- sst:01 sd:010203
2026-12-29T13:50:32.187+0900    info    [GNB] NG Setup successful with N2 IP: 192.168.0.131:9487
2026-12-29T13:50:33.187+0900    info    [TESTER] TESTING REGISTRATION USING IMSI 0000001000 UE
2026-12-29T13:50:33.187+0900    info    [GNB] Received incoming connection from new UE
2026-12-29T13:50:33.187+0900    info    [UE] Initiating Registration
2026-12-29T13:50:33.188+0900    info    [UE] Switched from state 0 to state 1
2026-12-29T13:50:33.194+0900    info    [GNB][SCTP] Receive message in 1 stream

2026-12-29T13:50:33.194+0900    info    [UE][NAS] Receive AuthReq
2026-12-29T13:50:33.195+0900    info    [UE] Switched from state 1 to state 2
2026-12-29T13:50:33.198+0900    info    [GNB][SCTP] Receive message in 1 stream

2026-12-29T13:50:33.198+0900    info    [UE][NAS] Receive SecModeCmd
2026-12-29T13:50:33.206+0900    info    [GNB][SCTP] Receive message in 1 stream

2026-12-29T13:50:33.206+0900    info    [GNB][UE] UE Context was created with successful
2026-12-29T13:50:33.206+0900    info    [GNB][UE] UE RAN ID 1
2026-12-29T13:50:33.206+0900    info    [GNB][UE] UE AMF ID 1
2026-12-29T13:50:33.206+0900    info    [GNB][UE] UE Mobility Restrict --Plmn-- Mcc: not informed Mnc: not informed
2026-12-29T13:50:33.206+0900    info    [GNB][UE] UE Masked Imeisv: 0000000000ffff01
2026-12-29T13:50:33.206+0900    info    [GNB][UE] Allowed Nssai-- Sst: [01] Sd: [010203]
2026-12-29T13:50:33.206+0900    info    [GNB][NGAP][AMF] Send Initial Context Setup Response.
2026-12-29T13:50:33.206+0900    info    [GNB] Initiating Initial Context Setup Response
2026-12-29T13:50:33.206+0900    info    [GNB][NGAP] No PDU Session to set up in InitialContextSetupResponse.
2026-12-29T13:50:33.206+0900    info    [UE][NAS] Receive RegAccept
2026-12-29T13:50:33.206+0900    info    [UE] Switched from state 2 to state 3
2026-12-29T13:50:33.206+0900    info    [UE] Initiating New PDU Session
2026-12-29T13:50:33.411+0900    info    [GNB][SCTP] Receive message in 1 stream

2026-12-29T13:50:33.411+0900    info    [UE][NAS] Receive CfgUpdateCmd
2026-12-29T13:50:33.411+0900    info    [UE] Initiating Configuration Update Complete
2026-12-29T13:50:33.440+0900    info    [GNB][SCTP] Receive message in 1 stream

2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] PDU Session was created with successful.
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] PDU Session Id: 1
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] NSSAI Selected --- sst: 01 sd: 010203
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] PDU Session Type: ipv4
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] QOS Flow Identifier: 1
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] Uplink Teid: 1
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] Downlink Teid: 1
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] Non-Dynamic-5QI: 9
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] Priority Level ARP: 8
2026-12-29T13:50:33.440+0900    info    [GNB][NGAP][UE] UPF Address: 192.168.13.151 :2152
2026-12-29T13:50:33.441+0900    info    [GNB] Initiating PDU Session Resource Setup Response
2026-12-29T13:50:33.441+0900    info    [UE][NAS] Receive DLNASTransport
2026-12-29T13:50:33.441+0900    info    [UE][NAS] PDU session 1 address: 10.45.0.2
2026-12-29T13:50:33.441+0900    info    [UE][NAS] PDU session DNN: internet
2026-12-29T13:50:33.441+0900    info    [UE][NAS] PDU session NSSAI: SST 1, SD 010203
2026-12-29T13:50:33.441+0900    info    [UE][NAS] PDU session QoS rules: add QosRule[ID:1,DQF:true,prec:255,QFI:1,MatchAll]
2026-12-29T13:50:33.469+0900    info    [UE][GTP] Interface gtp00000001000 has successfully been configured for UE 10.45.0.2
2026-12-29T13:50:33.469+0900    info    [UE][GTP] You can do traffic for this UE using VRF vrf0000001000, eg:
2026-12-29T13:50:33.469+0900    info    [UE][GTP] sudo ip vrf exec vrf0000001000 iperf3 -c IPERF_SERVER -p PORT -t 9000
```
To avoid writing `ip vrf exec vrf0000001000` command everytime you want to run a command in the context of the UE/VRF, run the command as follows.
```
# ip vrf exec vrf0000001000 bash
```
Then all the commands in the new shell will use the tunnel.

<a id="run_iperf3_server"></a>

### Run iPerf3 server on Data Network Gateway (VM-DN)

```
# iperf3 -s
```

<a id="try_ping_iperf3"></a>

### Try ping and iPerf3 client on VM2

Try ping and iperf3 client to the address(`192.168.16.152`) of N6 interface on Data Network Gateway.

e.g.) The UPF used in the measurement below is eUPF v0.7.2.
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=64 time=0.502 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=64 time=0.502 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=64 time=0.482 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=64 time=0.514 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=64 time=0.451 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=64 time=0.543 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=64 time=0.492 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=64 time=0.441 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=64 time=0.481 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=64 time=0.467 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9193ms
rtt min/avg/max/mdev = 0.441/0.487/0.543/0.028 ms
```
```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 48486 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   725 MBytes  6.07 Gbits/sec   54    612 KBytes       
[  5]   1.00-2.00   sec   768 MBytes  6.45 Gbits/sec   17    820 KBytes       
[  5]   2.00-3.00   sec   824 MBytes  6.90 Gbits/sec   22    860 KBytes       
[  5]   3.00-4.00   sec   913 MBytes  7.66 Gbits/sec   20    702 KBytes       
[  5]   4.00-5.00   sec   909 MBytes  7.62 Gbits/sec    0    945 KBytes       
[  5]   5.00-6.00   sec   824 MBytes  6.91 Gbits/sec   18    791 KBytes       
[  5]   6.00-7.00   sec   768 MBytes  6.44 Gbits/sec   56    550 KBytes       
[  5]   7.00-8.00   sec   826 MBytes  6.93 Gbits/sec    0    775 KBytes       
[  5]   8.00-9.00   sec   796 MBytes  6.67 Gbits/sec    0    958 KBytes       
[  5]   9.00-10.00  sec   722 MBytes  6.06 Gbits/sec    0   1001 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  7.99 GBytes  6.86 Gbits/sec  187            sender
[  5]   0.00-10.00  sec  7.99 GBytes  6.86 Gbits/sec                  receiver

iperf Done.
```

<a id="results"></a>

## Results

These measurements are the values measured between the IP address `10.45.0.0/16` assigned by PacketRusher on VM2 and the IP address `192.168.16.152` of the Data Network Gateway N6 interface on VM-DN.
The measurements were taken in the following pattern:

1. `iperf3 -c 192.168.16.152`  
2. `iperf3 -c 192.168.16.152 -u -b 5G`<br>**UDP packet loss** is a value measured under deliberate load (5 Gbps) in order to compare performance limits.  
3. `ping 192.168.16.152 -c 10`

| # | UPF | Date | TCP [1]<br>throughput | UDP [2]<br>throughput | UDP [2]<br>packet loss | RTT [3]<br>(msec) | 
| --- | --- | --- | --- | --- | --- | --- |
| a-1 | Open5GS UPF v2.8.0 (TUN) | 2026.12.27 | S:1.49 Gbps<br>R:1.49 Gbps | S:3.04 Gbps<br>R:1.38 Gbps | 54 % | 0.559 |
| a-2 | Open5GS UPF v2.8.0 (TAP) | 2026.12.27 | S:1.49 Gbps<br>R:1.49 Gbps | S:3.01 Gbps<br>R:1.15 Gbps | 62 % | 0.578 |
| b | free5GC UPF v1.4.0 | 2026.12.24 | S:5.15 Gbps<br>R:5.15 Gbps | S:2.83 Gbps<br>R:2.70 Gbps | 4.7 % | 0.484 |
| c | UPG-VPP v1.13.0 | 2024.03.25 | S:4.91 Gbps<br>R:4.91 Gbps | S:2.31 Gbps<br>R:2.22 Gbps | 4.2 % | 0.368 |
| d | eUPF v0.7.2 (native mode) | 2026.10.30 | S:6.86 Gbps<br>R:6.86 Gbps | S:2.88 Gbps<br>R:2.87 Gbps | 0.27 % | 0.487 |
| e-1 | OAI-CN5G-UPF v2.2.2<br>(Simple Switch) | 2026.12.21 | S:1.87 Gbps<br>R:1.87 Gbps | S:3.06 Gbps<br>R:1.56 Gbps | 48 % | 0.522 |
| e-2 | OAI-CN5G-UPF v2.2.2<br>(eBPF/XDP) | 2026.12.21 | S:6.97 Gbps<br>R:6.97 Gbps | S:2.91 Gbps<br>R:2.84 Gbps | 2.6 % | 0.361 |

<details><summary>a-1. Ping and iPerf3 logs for Open5GS UPF v2.8.0 (TUN)</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 42876 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   168 MBytes  1.41 Gbits/sec  717   83.6 KBytes       
[  5]   1.00-2.00   sec   153 MBytes  1.28 Gbits/sec  571    145 KBytes       
[  5]   2.00-3.00   sec   184 MBytes  1.54 Gbits/sec  943    104 KBytes       
[  5]   3.00-4.00   sec   181 MBytes  1.52 Gbits/sec  880   96.0 KBytes       
[  5]   4.00-5.00   sec   188 MBytes  1.57 Gbits/sec  969    106 KBytes       
[  5]   5.00-6.00   sec   189 MBytes  1.59 Gbits/sec  1006    100 KBytes       
[  5]   6.00-7.00   sec   178 MBytes  1.49 Gbits/sec  890    114 KBytes       
[  5]   7.00-8.00   sec   173 MBytes  1.45 Gbits/sec  673   94.6 KBytes       
[  5]   8.00-9.00   sec   176 MBytes  1.48 Gbits/sec  704    118 KBytes       
[  5]   9.00-10.00  sec   184 MBytes  1.55 Gbits/sec  962   83.6 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  1.73 GBytes  1.49 Gbits/sec  8315            sender
[  5]   0.00-10.00  sec  1.73 GBytes  1.49 Gbits/sec                  receiver

iperf Done.
```
```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 54807 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   335 MBytes  2.81 Gbits/sec  249992  
[  5]   1.00-2.00   sec   332 MBytes  2.78 Gbits/sec  247944  
[  5]   2.00-3.00   sec   363 MBytes  3.04 Gbits/sec  270929  
[  5]   3.00-4.00   sec   479 MBytes  4.02 Gbits/sec  357520  
[  5]   4.00-5.00   sec   363 MBytes  3.05 Gbits/sec  271169  
[  5]   5.00-6.00   sec   376 MBytes  3.15 Gbits/sec  280825  
[  5]   6.00-7.00   sec   299 MBytes  2.51 Gbits/sec  223597  
[  5]   7.00-8.00   sec   375 MBytes  3.15 Gbits/sec  280196  
[  5]   8.00-9.00   sec   364 MBytes  3.06 Gbits/sec  272072  
[  5]   9.00-10.00  sec   335 MBytes  2.81 Gbits/sec  250127  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  3.54 GBytes  3.04 Gbits/sec  0.000 ms  0/2704371 (0%)  sender
[  5]   0.00-10.00  sec  1.61 GBytes  1.38 Gbits/sec  0.031 ms  1473694/2704371 (54%)  receiver

iperf Done.
```
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=63 time=0.609 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=63 time=0.485 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=63 time=0.508 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=63 time=0.577 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=63 time=0.518 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=63 time=0.548 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=63 time=0.607 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=63 time=0.573 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=63 time=0.631 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=63 time=0.538 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9227ms
rtt min/avg/max/mdev = 0.485/0.559/0.631/0.045 ms
```

</details>

<details><summary>a-2. Ping and iPerf3 logs for Open5GS UPF v2.8.0 (TAP)</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 39046 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   169 MBytes  1.42 Gbits/sec  844    100 KBytes       
[  5]   1.00-2.00   sec   199 MBytes  1.67 Gbits/sec  935   89.1 KBytes       
[  5]   2.00-3.00   sec   176 MBytes  1.48 Gbits/sec  990   98.7 KBytes       
[  5]   3.00-4.00   sec   198 MBytes  1.66 Gbits/sec  814    119 KBytes       
[  5]   4.00-5.00   sec   164 MBytes  1.38 Gbits/sec  696   87.8 KBytes       
[  5]   5.00-6.00   sec   185 MBytes  1.55 Gbits/sec  981    101 KBytes       
[  5]   6.00-7.00   sec   186 MBytes  1.56 Gbits/sec  1008   89.1 KBytes       
[  5]   7.00-8.00   sec   184 MBytes  1.55 Gbits/sec  639    121 KBytes       
[  5]   8.00-9.00   sec   180 MBytes  1.51 Gbits/sec  921    115 KBytes       
[  5]   9.00-10.00  sec   131 MBytes  1.10 Gbits/sec  471   98.7 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  1.73 GBytes  1.49 Gbits/sec  8299            sender
[  5]   0.00-10.00  sec  1.73 GBytes  1.49 Gbits/sec                  receiver

iperf Done.
```
```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 42695 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   455 MBytes  3.82 Gbits/sec  340043  
[  5]   1.00-2.00   sec   450 MBytes  3.78 Gbits/sec  336413  
[  5]   2.00-3.00   sec   401 MBytes  3.36 Gbits/sec  299349  
[  5]   3.00-4.00   sec   369 MBytes  3.10 Gbits/sec  275707  
[  5]   4.00-5.00   sec   323 MBytes  2.71 Gbits/sec  241415  
[  5]   5.00-6.00   sec   297 MBytes  2.49 Gbits/sec  221700  
[  5]   6.00-7.00   sec   352 MBytes  2.95 Gbits/sec  262774  
[  5]   7.00-8.00   sec   287 MBytes  2.41 Gbits/sec  214525  
[  5]   8.00-9.00   sec   382 MBytes  3.21 Gbits/sec  285509  
[  5]   9.00-10.00  sec   268 MBytes  2.25 Gbits/sec  200321  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  3.50 GBytes  3.01 Gbits/sec  0.000 ms  0/2677756 (0%)  sender
[  5]   0.00-10.00  sec  1.34 GBytes  1.15 Gbits/sec  0.018 ms  1653182/2677645 (62%)  receiver

iperf Done.
```
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=63 time=0.609 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=63 time=0.611 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=63 time=0.563 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=63 time=0.594 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=63 time=0.594 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=63 time=0.578 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=63 time=0.599 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=63 time=0.575 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=63 time=0.546 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=63 time=0.513 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9204ms
rtt min/avg/max/mdev = 0.513/0.578/0.611/0.029 ms
```

</details>

<details><summary>b. Ping and iPerf3 logs for free5GC UPF v1.4.0</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 37756 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   571 MBytes  4.79 Gbits/sec  125   2.28 MBytes       
[  5]   1.00-2.00   sec   565 MBytes  4.74 Gbits/sec    0   2.46 MBytes       
[  5]   2.00-3.00   sec   641 MBytes  5.38 Gbits/sec    0   2.61 MBytes       
[  5]   3.00-4.00   sec   648 MBytes  5.44 Gbits/sec    0   2.73 MBytes       
[  5]   4.00-5.00   sec   649 MBytes  5.44 Gbits/sec    0   2.81 MBytes       
[  5]   5.00-6.00   sec   630 MBytes  5.28 Gbits/sec    7   2.14 MBytes       
[  5]   6.00-7.00   sec   624 MBytes  5.23 Gbits/sec    0   2.30 MBytes       
[  5]   7.00-8.00   sec   618 MBytes  5.19 Gbits/sec    0   2.40 MBytes       
[  5]   8.00-9.00   sec   642 MBytes  5.39 Gbits/sec    0   2.48 MBytes       
[  5]   9.00-10.00  sec   530 MBytes  4.44 Gbits/sec    0   2.57 MBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  6.00 GBytes  5.15 Gbits/sec  132            sender
[  5]   0.00-10.01  sec  6.00 GBytes  5.15 Gbits/sec                  receiver

iperf Done.
```
```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 46683 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   349 MBytes  2.92 Gbits/sec  260381  
[  5]   1.00-2.00   sec   376 MBytes  3.15 Gbits/sec  280763  
[  5]   2.00-3.00   sec   355 MBytes  2.98 Gbits/sec  265391  
[  5]   3.00-4.00   sec   469 MBytes  3.93 Gbits/sec  350153  
[  5]   4.00-5.00   sec   300 MBytes  2.51 Gbits/sec  223897  
[  5]   5.00-6.00   sec   345 MBytes  2.89 Gbits/sec  257390  
[  5]   6.00-7.00   sec   302 MBytes  2.53 Gbits/sec  225610  
[  5]   7.00-8.00   sec   362 MBytes  3.04 Gbits/sec  270657  
[  5]   8.00-9.00   sec   242 MBytes  2.03 Gbits/sec  180822  
[  5]   9.00-10.00  sec   276 MBytes  2.31 Gbits/sec  205932  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  3.30 GBytes  2.83 Gbits/sec  0.000 ms  0/2520996 (0%)  sender
[  5]   0.00-10.00  sec  3.14 GBytes  2.70 Gbits/sec  0.004 ms  117838/2520996 (4.7%)  receiver

iperf Done.
```
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=63 time=0.440 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=63 time=0.534 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=63 time=0.559 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=63 time=0.530 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=63 time=0.526 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=63 time=0.419 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=63 time=0.470 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=63 time=0.449 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=63 time=0.445 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=63 time=0.468 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9242ms
rtt min/avg/max/mdev = 0.419/0.484/0.559/0.046 ms
```

</details>

<details><summary>c. Ping and iPerf3 logs for UPG-VPP v1.13.0</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 44088 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   736 MBytes  6.16 Gbits/sec  180    847 KBytes       
[  5]   1.00-2.00   sec   655 MBytes  5.50 Gbits/sec  201    825 KBytes       
[  5]   2.00-3.00   sec   619 MBytes  5.19 Gbits/sec   20    684 KBytes       
[  5]   3.00-4.00   sec   536 MBytes  4.49 Gbits/sec   92    612 KBytes       
[  5]   4.00-5.00   sec   475 MBytes  3.98 Gbits/sec   39    614 KBytes       
[  5]   5.00-6.00   sec   557 MBytes  4.68 Gbits/sec   20    614 KBytes       
[  5]   6.00-7.00   sec   575 MBytes  4.82 Gbits/sec    0    884 KBytes       
[  5]   7.00-8.00   sec   565 MBytes  4.74 Gbits/sec   30    659 KBytes       
[  5]   8.00-9.00   sec   497 MBytes  4.17 Gbits/sec    4    620 KBytes       
[  5]   9.00-10.00  sec   511 MBytes  4.28 Gbits/sec    8    701 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  5.72 GBytes  4.91 Gbits/sec  594            sender
[  5]   0.00-10.00  sec  5.72 GBytes  4.91 Gbits/sec                  receiver

iperf Done.
```
```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 60094 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   272 MBytes  2.28 Gbits/sec  203002  
[  5]   1.00-2.00   sec   241 MBytes  2.03 Gbits/sec  180358  
[  5]   2.00-3.00   sec   305 MBytes  2.56 Gbits/sec  227973  
[  5]   3.00-4.00   sec   333 MBytes  2.79 Gbits/sec  248494  
[  5]   4.00-5.00   sec   196 MBytes  1.65 Gbits/sec  146680  
[  5]   5.00-6.00   sec   303 MBytes  2.54 Gbits/sec  225961  
[  5]   6.00-7.00   sec   214 MBytes  1.79 Gbits/sec  159690  
[  5]   7.00-8.00   sec   286 MBytes  2.40 Gbits/sec  213443  
[  5]   8.00-9.00   sec   284 MBytes  2.38 Gbits/sec  211800  
[  5]   9.00-10.00  sec   325 MBytes  2.72 Gbits/sec  242581  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  2.69 GBytes  2.31 Gbits/sec  0.000 ms  0/2059982 (0%)  sender
[  5]   0.00-10.00  sec  2.58 GBytes  2.22 Gbits/sec  0.005 ms  87000/2059982 (4.2%)  receiver

iperf Done.
```
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=63 time=0.349 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=63 time=0.452 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=63 time=0.307 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=63 time=0.375 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=63 time=0.358 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=63 time=0.308 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=63 time=0.374 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=63 time=0.381 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=63 time=0.329 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=63 time=0.448 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9226ms
rtt min/avg/max/mdev = 0.307/0.368/0.452/0.047 ms
```

</details>

<details><summary>d. Ping and iPerf3 logs for eUPF v0.7.2 (native mode)</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 48486 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   725 MBytes  6.07 Gbits/sec   54    612 KBytes       
[  5]   1.00-2.00   sec   768 MBytes  6.45 Gbits/sec   17    820 KBytes       
[  5]   2.00-3.00   sec   824 MBytes  6.90 Gbits/sec   22    860 KBytes       
[  5]   3.00-4.00   sec   913 MBytes  7.66 Gbits/sec   20    702 KBytes       
[  5]   4.00-5.00   sec   909 MBytes  7.62 Gbits/sec    0    945 KBytes       
[  5]   5.00-6.00   sec   824 MBytes  6.91 Gbits/sec   18    791 KBytes       
[  5]   6.00-7.00   sec   768 MBytes  6.44 Gbits/sec   56    550 KBytes       
[  5]   7.00-8.00   sec   826 MBytes  6.93 Gbits/sec    0    775 KBytes       
[  5]   8.00-9.00   sec   796 MBytes  6.67 Gbits/sec    0    958 KBytes       
[  5]   9.00-10.00  sec   722 MBytes  6.06 Gbits/sec    0   1001 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  7.99 GBytes  6.86 Gbits/sec  187            sender
[  5]   0.00-10.00  sec  7.99 GBytes  6.86 Gbits/sec                  receiver

iperf Done.
```
```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 52275 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   318 MBytes  2.66 Gbits/sec  237145  
[  5]   1.00-2.00   sec   327 MBytes  2.74 Gbits/sec  244024  
[  5]   2.00-3.00   sec   302 MBytes  2.53 Gbits/sec  225320  
[  5]   3.00-4.00   sec   448 MBytes  3.75 Gbits/sec  334429  
[  5]   4.00-5.00   sec   371 MBytes  3.11 Gbits/sec  276818  
[  5]   5.00-6.00   sec   391 MBytes  3.28 Gbits/sec  292089  
[  5]   6.00-7.00   sec   386 MBytes  3.24 Gbits/sec  287937  
[  5]   7.00-8.00   sec   296 MBytes  2.49 Gbits/sec  221373  
[  5]   8.00-9.00   sec   295 MBytes  2.47 Gbits/sec  220072  
[  5]   9.00-10.00  sec   300 MBytes  2.52 Gbits/sec  224164  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  3.35 GBytes  2.88 Gbits/sec  0.000 ms  0/2563371 (0%)  sender
[  5]   0.00-10.00  sec  3.34 GBytes  2.87 Gbits/sec  0.006 ms  6947/2563371 (0.27%)  receiver

iperf Done.
```
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=64 time=0.502 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=64 time=0.502 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=64 time=0.482 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=64 time=0.514 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=64 time=0.451 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=64 time=0.543 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=64 time=0.492 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=64 time=0.441 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=64 time=0.481 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=64 time=0.467 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9193ms
rtt min/avg/max/mdev = 0.441/0.487/0.543/0.028 ms
```

</details>

</details>

<details><summary>e-1. Ping and iPerf3 logs for OAI-CN5G-UPF v2.2.2 (Simple Switch)</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 33020 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   177 MBytes  1.48 Gbits/sec  113    185 KBytes       
[  5]   1.00-2.00   sec   263 MBytes  2.21 Gbits/sec  207    195 KBytes       
[  5]   2.00-3.00   sec   228 MBytes  1.91 Gbits/sec  124    154 KBytes       
[  5]   3.00-4.00   sec   182 MBytes  1.53 Gbits/sec   81    213 KBytes       
[  5]   4.00-5.00   sec   171 MBytes  1.43 Gbits/sec   92    140 KBytes       
[  5]   5.00-6.00   sec   258 MBytes  2.16 Gbits/sec  245    151 KBytes       
[  5]   6.00-7.00   sec   226 MBytes  1.90 Gbits/sec  122    196 KBytes       
[  5]   7.00-8.00   sec   224 MBytes  1.87 Gbits/sec  151    195 KBytes       
[  5]   8.00-9.00   sec   249 MBytes  2.09 Gbits/sec  210    156 KBytes       
[  5]   9.00-10.00  sec   256 MBytes  2.15 Gbits/sec  138    167 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  2.18 GBytes  1.87 Gbits/sec  1483            sender
[  5]   0.00-10.00  sec  2.18 GBytes  1.87 Gbits/sec                  receiver

iperf Done.
```
```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 44578 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   355 MBytes  2.97 Gbits/sec  265127  
[  5]   1.00-2.00   sec   384 MBytes  3.22 Gbits/sec  286583  
[  5]   2.00-3.00   sec   354 MBytes  2.97 Gbits/sec  264518  
[  5]   3.00-4.00   sec   369 MBytes  3.10 Gbits/sec  275904  
[  5]   4.00-5.00   sec   450 MBytes  3.78 Gbits/sec  336077  
[  5]   5.00-6.00   sec   273 MBytes  2.29 Gbits/sec  203563  
[  5]   6.00-7.00   sec   387 MBytes  3.25 Gbits/sec  289362  
[  5]   7.00-8.00   sec   442 MBytes  3.70 Gbits/sec  329737  
[  5]   8.00-9.00   sec   354 MBytes  2.97 Gbits/sec  264014  
[  5]   9.00-10.00  sec   284 MBytes  2.38 Gbits/sec  212347  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  3.57 GBytes  3.06 Gbits/sec  0.000 ms  0/2727232 (0%)  sender
[  5]   0.00-10.21  sec  1.86 GBytes  1.56 Gbits/sec  0.007 ms  1306468/2727161 (48%)  receiver

iperf Done.
```
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=63 time=0.432 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=63 time=0.560 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=63 time=0.574 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=63 time=0.569 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=63 time=0.520 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=63 time=0.488 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=63 time=0.526 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=63 time=0.476 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=63 time=0.554 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=63 time=0.524 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9215ms
rtt min/avg/max/mdev = 0.432/0.522/0.574/0.043 ms
```

</details>

</details>

<details><summary>e-2. Ping and iPerf3 logs for OAI-CN5G-UPF v2.2.2 (eBPF/XDP)</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 56828 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   782 MBytes  6.55 Gbits/sec  166    621 KBytes       
[  5]   1.00-2.00   sec   858 MBytes  7.20 Gbits/sec   23    664 KBytes       
[  5]   2.00-3.00   sec   770 MBytes  6.46 Gbits/sec    0    808 KBytes       
[  5]   3.00-4.00   sec   781 MBytes  6.55 Gbits/sec   43    701 KBytes       
[  5]   4.00-5.00   sec   694 MBytes  5.82 Gbits/sec   26    618 KBytes       
[  5]   5.00-6.00   sec   866 MBytes  7.27 Gbits/sec    0   1.03 MBytes       
[  5]   6.00-7.00   sec   878 MBytes  7.36 Gbits/sec   58    819 KBytes       
[  5]   7.00-8.00   sec   917 MBytes  7.69 Gbits/sec   10    912 KBytes       
[  5]   8.00-9.00   sec   910 MBytes  7.63 Gbits/sec   43    964 KBytes       
[  5]   9.00-10.00  sec   766 MBytes  6.43 Gbits/sec   38    850 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  8.11 GBytes  6.97 Gbits/sec  407            sender
[  5]   0.00-10.00  sec  8.11 GBytes  6.97 Gbits/sec                  receiver

iperf Done.
```
```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 10.45.0.2 port 51028 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   335 MBytes  2.81 Gbits/sec  250139  
[  5]   1.00-2.00   sec   370 MBytes  3.10 Gbits/sec  276131  
[  5]   2.00-3.00   sec   303 MBytes  2.54 Gbits/sec  226295  
[  5]   3.00-4.00   sec   348 MBytes  2.92 Gbits/sec  260031  
[  5]   4.00-5.00   sec   344 MBytes  2.88 Gbits/sec  256591  
[  5]   5.00-6.00   sec   309 MBytes  2.59 Gbits/sec  230455  
[  5]   6.00-7.00   sec   443 MBytes  3.72 Gbits/sec  330621  
[  5]   7.00-8.00   sec   350 MBytes  2.93 Gbits/sec  261389  
[  5]   8.00-9.00   sec   339 MBytes  2.84 Gbits/sec  253088  
[  5]   9.00-10.00  sec   334 MBytes  2.80 Gbits/sec  249168  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  3.39 GBytes  2.91 Gbits/sec  0.000 ms  0/2593908 (0%)  sender
[  5]   0.00-10.00  sec  3.30 GBytes  2.84 Gbits/sec  0.008 ms  68712/2593908 (2.6%)  receiver

iperf Done.
```
```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=64 time=0.296 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=64 time=0.386 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=64 time=0.414 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=64 time=0.351 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=64 time=0.323 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=64 time=0.331 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=64 time=0.375 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=64 time=0.375 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=64 time=0.366 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=64 time=0.399 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9255ms
rtt min/avg/max/mdev = 0.296/0.361/0.414/0.034 ms
```

</details>

<a id="summary"></a>

### Summary

These measurement results show that eBPF/XDP-based eUPF and OAI-CN5G-UPF have relatively outstanding performance even on Proxmox VE VM.
Although I was unable to confirm any performance differences between eUPF and OAI-CN5G-UPF through this simple measurement, I speculate that performance differences can be confirmed through other measurement methods and analyses.
In general, the measurement environment, conditions and tools have a significant impact on the measurement results.

If measuring using virtual machines, it would be better to measure on VMs on a hypervisor such as Proxmox VE.
Also, it is good to select VirtIO as the network interface to ensure that the network does not become a bottleneck in the measurement.

It is very simple mesurement and may not be very meaningful when measuring between virtual machines, but it may be a little helpful when comparing the relative performance of UPF. I would appreciate it if you could use this as a reference as a configuration example when measuring with real devices.

<a id="n6_performance"></a>

### Performance of N6 interface only

Please refer to [this](https://github.com/s5uishida/proxmox_ve_tips#virtio_nic) for the raw network performance benchmark results using iPerf3 and Ping between VMs on my Proxmox VE. These measurements were taken on the N6 interface, so this is not traffic over GTP-U.

---

I would like to thank all the excellent developers and contributors who created PacketRusher and other great systems and tools.

<a id="changelog"></a>

## Changelog (summary)

- [2026.12.31] Measured eUPF and OAI-CN5G-UPF again.
- [2026.12.29] OAI-CN5G-UPF was added to the benchmark targets, the VM OS was updated for all UPFs, and all UPFs except UPG-VPP were upgraded to newer versions. Subsequently, the performance of each UPF was re-measured on Proxmox VE 9.3.1.
- [2025.01.21] Initial release. This measurement using PacketRusher is an update version in which the virtualization environment has been changed from Virtualbox to Proxmox VE. The previous measurements on Virtualbox VMs can be found below.  
  [Simple Measurement of UPF Performance](https://github.com/s5uishida/simple_measurement_of_upf_performance)
