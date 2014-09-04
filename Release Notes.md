### 0.9.2

##### New Features

* [Issue 5](https://github.com/adjacentlink/emane/issues/5): Added *libemane* pkg-config support.
* [Issue 6](https://github.com/adjacentlink/emane/issues/6): Added *EMANE_VERSION* preprocessor macros to support conditional plugin compilation based on version.
* [Issue 7](https://github.com/adjacentlink/emane/issues/7): Added *FrequencyOfInterestControlMessage* to allow a radio model to select the receive frequencies for its associated Physical Layer instance.
* [Issue 9](https://github.com/adjacentlink/emane/issues/9): Added the ability to instantiate transport plugins within the emulator as NEM layer stack entries. This change requires modification to all platform and NEM XML files due to DTD changes. For the most common EMANE use case, one emulator instance running per node, this feature removes the need to run *emanetransportd*.

 The new *platform.dtd* and *nem.dtd* require transport elements to be at the top of the layer stack.
 ```XML
<!DOCTYPE nem SYSTEM "file:///usr/share/emane/dtd/nem.dtd">
<nem>
  <transport definition="transvirtual.xml"/>
  <mac definition="rfpipemac.xml"/>
  <phy>
    <param name="fixedantennagain"         value="0.0"/>
    <param name="fixedantennagainenable"   value="on"/>
    <param name="bandwidth"                value="1M"/>
    <param name="noisemode"                value="outofband"/>
    <param name="propagationmodel"         value="precomputed"/>
    <param name="systemnoisefigure"        value="4.0"/>
    <param name="subid"                    value="2"/>
    <param name="txpower"                  value="0.0"/>
  </phy>
</nem>
```
 When using transports internal to the NEM, it is no longer necessary to specify *platformendpoint* and *transportendpoint*.
 ```XML
<!DOCTYPE platform SYSTEM "file:///usr/share/emane/dtd/platform.dtd">
<platform>
  <param name="otamanagerchannelenable" value="on"/>
  <param name="otamanagerdevice" value="eth1"/>
  <param name="otamanagergroup" value="224.1.2.8:45702"/>
  <param name="eventservicegroup" value="224.1.2.8:45703"/>
  <param name="eventservicedevice" value="eth1"/>
  <param name="controlportendpoint" value="0.0.0.0:47000"/>

  <nem id="1" definition="rfpipenem.xml">
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.1"/>
      <param name="mask" value="255.255.255.0"/>
    </transport>
    </nem>
</platform>
 ```
 Use the platforml XML nem attribute *transport="external"* in order to specify that an NEM will be connecting to an external transport either managed by *emanetransportd* or embedded in another application.
 ```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE platform SYSTEM "file:///usr/share/emane/dtd/platform.dtd">
<platform>
  <param name="otamanagerchannelenable" value="on"/>
  <param name="otamanagerdevice" value="eth1"/>
  <param name="otamanagergroup" value="224.1.2.8:45702"/>
  <param name="eventservicegroup" value="224.1.2.8:45703"/>
  <param name="eventservicedevice" value="eth1"/>
  <param name="controlportendpoint" value="0.0.0.0:47000"/>

  <nem id="1" definition="rfpipenem.xml" transport="external">
    <param name="platformendpoint" value="10.99.0.100:8201"/>
    <param name="transportendpoint" value="10.99.0.1:8301"/>
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.1"/>
      <param name="mask" value="255.255.255.0"/>
    </transport>
  </nem>
</platform>
```
* [Issue 12](https://github.com/adjacentlink/emane/issues/12): Timer Service internal interval timer switched to *CLOCK_REALTIME* from *CLOCK_MONOTONIC*.
* [Issue 13](https://github.com/adjacentlink/emane/issues/13): Added Vector Track and Speed over Ground (VTG) NMEA sentence support to *gpsdlocationagent*.

##### Bugs

* [Issue 1](https://github.com/adjacentlink/emane/issues/1): Fixed *emanegentransportxml* to address external entity changes in libxml2. Script was rewritten in Python.
* [Issue 2](https://github.com/adjacentlink/emane/issues/2): Fixed Log Service buffer overflow.
* [Issue 8](https://github.com/adjacentlink/emane/issues/8): Fixed flow control token grant acknowledgment race condition.
* [Issue 10](https://github.com/adjacentlink/emane/issues/10): Fixed Physical Layer *LocationEventInfoTable* orientation reporting error.
* [Issue 14](https://github.com/adjacentlink/emane/issues/14): Fixed *emanesh* boolean configuration parameter conversion logic.

---
### 0.9.1

* Source tree layout changed to reflect namespace layout
* Serialized messages, events and headers migrated to Google Protocol Buffers
* Substantial reduction of ACE usage
* EEL generator and Comm Effect model added to main distribution
* Antenna Profile, Emulation Script  and MITRE Mobility generators dropped
* Migrated to C++11
* Added additional statistic types
* Added two dimensional statistic tables
* Added common layer statistics to all radio models and the emulator physical layer
* Added support for running-state configuration modification
* Event addressing modified to only target NEM Ids
* Added registrar for configuration items, statistics, statistic tables, and events
* Added control message lists to all Functor Queue Messaging API *process* methods capable of processing control messages
* *processConfiguration* added to Functor Queue Messaging API to handle running-state configuration changes
* Replaced timer service with Linux interval timers
* Added *emaneinfo* application to generate plugin manifest XML documentation
* Replaced Debug Port with Remote Control Port API. See [specification](https://github.com/adjacentlink/emane/blob/v0.9.1/src/libemane/remotecontrolportapi.proto).
* Added the EMANE Shell (*emanesh*), an interactive Remote Control Port client.
* Added Radio-to-Router Interface (R2RI) control message support to RF Pipe and IEEE 802.11abg models. Messages provide a common set of radio metrics that can be used by clients supporting various radio-to-router protocols such as PPPoE, DLEP, etc.
* Added *DownstreamPacket::attachEvent* to attach events to a packet for transmission across the OTA Channel instead of the Event Channel. When attached, events are received as part of an OTA packet transmission. They are deserialized and pushed onto the Functor Queue Messaging API before the upstream packet is enqueued, providing a guarantee of event processing  prior to packet processing.
* Universal PHY replaced by the emulator physical layer
* New Spectrum Service provides radio models with spectrum information for use when calculating SINR and in support of Dynamic Spectrum Access (DSA)
* Relocated  RF Pipe latency and jitter capability to downstream  processing in order to align with EoR spectrum querying
* Log Service modified to off load logging to a low priority thread 
* DTD modifications

--
### Fork
Forked DRS CenGen LLC EMANE 0.8.1. See [COPYING](https://github.com/adjacentlink/emane/blob/master/COPYING).