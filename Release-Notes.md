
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
* Added Radio-to-Router Interface (R2RI) control message support to RF Pipe and IEEE 802.11abg models. Message provide a common set of radio metrics that can be used by clients supporting various radio-to-router protocols such as PPPoE, DLEP, etc.
* Added *DownstreamPacket::attachEvent* to attach events to a packet for transmission across the OTA Channel instead of the Event Channel. When attached events are received as part of an OTA packet transmission, they are deserialized and pushed onto the Functor Queue Messaging API before the upstream packet is enqueued. Providing a guarantee of event processing  prior to packet processing.
* Universal PHY replaced by the emulator physical layer
* New Spectrum Service provides radio models with spectrum information for use when calculating SINR and in support of Dynamic Spectrum Access (DSA) by requesting a spectrum window over a valid time interval independent of upstream packet reception.
* Relocated  RF Pipe latency and jitter capability to downstream  processing in order to align with EoR spectrum querying
* Log Service modified to off load logging to a low priority thread 
* DTD modifications

--
### Fork
Forked DRS CenGen LLC EMANE 0.8.1. See [COPYING](https://github.com/adjacentlink/emane/blob/master/COPYING).