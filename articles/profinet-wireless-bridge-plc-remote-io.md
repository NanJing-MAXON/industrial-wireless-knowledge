# How to Choose a PROFINET Wireless Bridge for PLCs and Remote I/O

Choose a **PROFINET wireless bridge** by checking the communication mode, the update time of each remote I/O station and the radio path at the machine. For ordinary PROFINET Real Time (RT) traffic, ask the supplier to demonstrate device startup, cyclic exchange and recovery with your controller and I/O hardware.

Consider a packaging line with a remote input/output (I/O) rack on a moving carriage. The programmable logic controller (PLC) stays in the main cabinet. A pair of radios could remove the Ethernet cable from the moving section. The carriage still needs power, and the controller still needs fresh input data when the carriage passes behind the machine frame.

![PLC and remote I/O connected by a local radio and a remote radio on a moving carriage.](https://www.mxcomm.cn/images/technicalshare/ProfinetWirelessBridgeRemoteIO.jpg)

Illustrative carriage layout. The radio pair carries data. Power for the remote terminal and I/O stays on the carriage.

**In this guide**

- [Which PROFINET functions must the bridge support?](https://www.mxcomm.cn/support/technical-share/4036.html#a1-s1) 
- [Why can a reachable I/O station still fail to start?](https://www.mxcomm.cn/support/technical-share/4036.html#a1-s2) 
- [How much time can the wireless path use?](https://www.mxcomm.cn/support/technical-share/4036.html#a1-s3) 
- [Where should the radios and antennas go?](https://www.mxcomm.cn/support/technical-share/4036.html#a1-s4) 
- [How do you test PROFINET over wireless before acceptance?](https://www.mxcomm.cn/support/technical-share/4036.html#a1-s5) 
- [What else should a buyer ask before ordering?](https://www.mxcomm.cn/support/technical-share/4036.html#a1-s6)

## Which PROFINET functions must the bridge support?

Before specifying a wireless PROFINET bridge, read the controller project to identify the communication mode. [PI North America explains the difference between RT and IRT](https://us.profinet.com/profinet-rt-vs-irt/). PROFINET RT can run over a suitable wireless link. Conventional Wi-Fi cannot provide the synchronization that Isochronous Real Time (IRT) requires. If the project specifies IRT, review the control architecture first.

Check which devices actually use the cable you intend to replace. A machine may have an IRT drive group on one section and ordinary RT remote I/O on another. Draw the proposed wireless section on the network diagram. The requirements of the devices whose frames cross that section should drive the evaluation.

| Project record | What to collect | Decision it supports |
| --- | --- | --- |
| Controller and remote stations | Order numbers, firmware, interface modules and device descriptions | Which hardware to put on the test bench |
| Cyclic data | Update time per station, input and output bytes, device count | Which traffic load the supplier should reproduce |
| Fault handling | Watchdog settings, allowed interruption and restart policy | When the process must detect lost communication |
| Engineering functions | Device naming, topology checks and replacement procedure | Which services must work during maintenance |
| Installation | Available power, enclosure, antenna location and travel path | Which terminals and mounting arrangements to review |

Keep safety functions separate in the requirements list. A statement of PROFINET support gives no approval for PROFIsafe or for a complete machine safety function. Obtain the relevant documentation and arrange a separate engineering review for those functions.

## Why can a reachable I/O station still fail to start?

A ping checks an IP path. PROFINET uses additional Ethernet services during commissioning and operation. The engineering tool and controller use [Discovery and basic Configuration Protocol (DCP)](https://profinetuniversity.com/naming-addressing/profinet-dcp/) to identify devices and manage names and addresses. Cyclic RT frames also travel directly over Ethernet.

Put the engineering computer on the side of the bridge where maintenance staff will use it. Check that the tool finds each intended station and that the device name agrees with the project. Then start the controller connection and confirm that a known test input reaches the correct channel. Repeat the exercise with every planned remote station connected.

If the plant relies on topology-based replacement, put a spare device through the approved replacement procedure on the bench. A system that works with a preconfigured station may still give a technician trouble when a blank replacement arrives.

## How much time can the wireless path use?

The **I/O update time** is the configured interval for refreshing data. Link delay measures the time a frame spends in transit. Variation in delay can leave an unusually long gap between arrivals even when most frames arrive quickly. The watchdog determines when missing cyclic data triggers a fault.

[Siemens describes the wireless design considerations in its STEP 7 manual](https://support.industry.siemens.com/cs/attachments/49948856/profinet_step7_function_manual_en-US_en-US.pdf). Several stations can share radio capacity. Evaluate their combined traffic at the chosen update settings, including traffic from an engineering workstation 

![PROFINET timing comparison showing the I/O update interval, frame delay and watchdog time.](https://www.mxcomm.cn/images/technicalshare/ProfinetUpdateTimeLatencyWatchdog.jpg)

Ask for the configured interval and the measured arrival gaps under the same test load.

Suppose the project calls for a 4 ms update interval. Ask the supplier to run the specified load at that setting and report the distribution of arrival gaps, the longest observed gap, any station faults and the test duration. The 4 ms figure on its own tells you neither the one-way delay nor the response time from a sensor change to an actuator command.

Define the allowed response with the controls engineer before testing. If a brief obstruction can interrupt a time-critical function beyond that limit, review whether the function belongs on the moving equipment with a local controller.

## Where should the radios and antennas go?

Survey the antenna path throughout the machine cycle. The far end of travel may have a clear line of sight while a nearby steel column blocks the path halfway along the rail. Mark the antenna heights, metalwork and moving loads on a simple plan.

For a cabinet installation, check how the antenna leads exit the enclosure and where the antennas can be mounted. For a field installation, confirm cable entries, connector protection and local power. If the machine crosses access point coverage areas, treat handover as an additional design requirement and measure the interruption it introduces.

The [MAXON MXLink wireless PLC communication range](https://www.mxcomm.cn/products/industrial-wireless/wireless-plc-communication.html) offers several installation formats for PROFINET IO projects. Select the enclosure and interfaces for the site, then verify the proposed pair against the communication requirements.

| Installation | Model to review | What to check on the drawing |
| --- | --- | --- |
| Protected control cabinet | [RT6000 RT](https://www.mxcomm.cn/products/industrial-wireless/wireless-plc-communication/4025.html), IP41 DIN-rail terminal with two Gigabit RJ45 ports | Cabinet space, supply, external SMA antenna connections and cable routing |
| Field mounting | [RT6000 Fix](https://www.mxcomm.cn/products/industrial-wireless/wireless-plc-communication/4026.html), IP68 with Gigabit RJ45 and SFP interfaces | 48 V IEEE 802.3bt PoE++ source, cable entries and mounting position |
| Project with hazardous-area requirements | [RT6000 Ex](https://www.mxcomm.cn/products/industrial-wireless/wireless-plc-communication/4028.html), IP68 stainless steel enclosure | Obtain the documents for the exact model and verify the marking, installation conditions and local acceptance with the project team |

The RT and Fix specifications list distances up to 100 m under conditions that depend on the installation. A shorter path with moving obstructions can still require a different antenna position. Include the proposed antenna arrangement in the site trial.

## How do you test PROFINET over wireless before acceptance?

A useful acceptance test shows whether the installed PLC and remote I/O meet agreed limits through startup, operation and recovery. Establish the wired baseline first. Use the same device versions, I/O configuration and background traffic when the radios are added.

![PROFINET bridge acceptance sequence from wired baseline and startup through full load and recovery.](https://www.mxcomm.cn/images/technicalshare/ProfinetWirelessBridgeAcceptanceTest.jpg)

Save the same configuration details at every stage so that the wired and wireless results remain comparable.

| Test | Record | Acceptance question |
| --- | --- | --- |
| Wired reference | Device list, working project and any existing alarms | Does the original system meet its requirements? |
| Cold start on the test bench | Which station appears first, startup time and diagnostic events | Can every station reach cyclic exchange within the agreed start window? |
| Full operating load | Update settings, data validity, largest arrival gaps and faults | Do all stations meet their timing and quality limits for the agreed duration? |
| Movement and blockage | Machine position, antenna location and time of any event | Does the result hold throughout the required travel path? |
| Approved interruption and recovery test | Alarm time, output response, link return and first valid I/O | Does the system detect and recover from loss as the design requires? |

Use a controlled test setup for interruption and restart checks. Preserve the configuration files, firmware versions and event logs with the signed test record. Record the actual number of cycles or time observed so that later tests can be compared on equal terms.

## What else should a buyer ask before ordering?

Ask the supplier to identify the terminal pair, firmware, antenna arrangement and evidence behind the proposed configuration. A test report is most useful when it names the same traffic pattern and site conditions as your application.

### Can I keep the existing PLC program?

Transparent transport can preserve the existing I/O data exchange. Network configuration, timing or recovery settings may still need engineering changes. Compare the original project with the accepted test configuration before promising an unchanged retrofit.

### Will an ordinary wireless Ethernet bridge carry PROFINET?

Some designs can carry the required traffic. Ask for evidence of DCP discovery, RT exchange and downstream device handling in the proposed operating mode. Include any required topology functions in the test.

### Do both ends need power?

Yes. Provide a suitable supply for each terminal and for the remote devices. Mark every retained power connection on the retrofit drawing, especially where one cable carrier currently holds both power and Ethernet.

## Request a PROFINET bridge selection

Send MAXON your PLC and remote I/O models, update times, station count and a sketch of the full travel path. Include the available power and the longest interruption your process can tolerate. [info@maxonc.com](mailto:info@maxonc.com)

**Original article:** [How to Choose a PROFINET Wireless Bridge for PLCs and Remote I/O](https://www.mxcomm.cn/support/technical-share/4036.html)

**Website:** [https://www.mxcomm.cn/](https://www.mxcomm.cn/)

**Email:** [info@maxonc.com](mailto:info@maxonc.com)
