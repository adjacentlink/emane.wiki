## <a name='Contents'></a>Contents
* [Features](#Features)
* [Configuration Parameters](#Configuration Parameters)
* [Example XML](#Example XML)
* [Statistics](#Statistics)
* [Statistic Tables](#Statistic Tables)

---
##<a name='Features'></a>Features


---
##<a name='Configuration Parameters'></a>Configuration Parameters
The following configuration parameters are available to tailor layer functionality:
* [bandwidth](\#bandwidth)
* [fixedantennagain](\#fixedantennagain)
* [fixedantennagainenable](\#fixedantennagainenable)
* [frequency](\#frequency)
* [frequencyofinterest](\#frequencyofinterest)
* [noisebinsize](\#noisebinsize)
* [noisemaxclampenable](\#noisemaxclampenable)
* [noisemaxmessagepropagation](\#noisemaxmessagepropagation)
* [noisemaxsegmentduration](\#noisemaxsegmentduration)
* [noisemaxsegmentoffset](\#noisemaxsegmentoffset)
* [noisemode](\#noisemode)
* [propagationmodel](\#propagationmodel)
* [subid](\#subid)
* [systemnoisefigure](\#systemnoisefigure)
* [timesyncthreshold](\#timesyncthreshold)
* [txpower](\#txpower)

###<a name='bandwidth'></a>**bandwidth**
Defines receiver bandwidth in Hz and also serves as the default bandwidth for OTA transmissions when not provided by the MAC.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1,18446744073709551615]   
*Default Value(s):* 1000000   

###<a name='fixedantennagain'></a>**fixedantennagain**
Defines the antenna gain in dBi and is valid only when fixedantennagainenable is enabled.

*Type:* double   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [-DOUBLE_MAX,DOUBLE_MAX]   
*Default Value(s):* 0.000000   

###<a name='fixedantennagainenable'></a>**fixedantennagainenable**
Defines whether fixed antenna gain is used or whether antenna profiles are in use.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* yes   

###<a name='frequency'></a>**frequency**
Defines the default transmit center frequency in Hz when not provided by the MAC. This value is included in the Common PHY Header of all transmitted OTA packets.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1,18446744073709551615]   
*Default Value(s):* 2347000000   

###<a name='frequencyofinterest'></a>**frequencyofinterest**
Defines a set of center frequencies in Hz that are monitored for reception as either in-band or out-of-band.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,18446744073709551615]   
*Value Range:* [0,18446744073709551615]   
*Default Value(s):* 2347000000   

###<a name='noisebinsize'></a>**noisebinsize**
Defines the noise bin size in microseconds and translates into timing accuracy associated with aligning the start and end of reception times of multiple packets for modeling of interference effects.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1,18446744073709551615]   
*Default Value(s):* 20   

###<a name='noisemaxclampenable'></a>**noisemaxclampenable**
Defines whether segment offset, segment duration and message propagation associated with a received packet will be clamped to their respective maximums defined by noisemaxsegmentoffset, noisemaxsegmentduration and noisemaxmessagepropagation. When disabled, any packet with an above max value will be dropped.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   

###<a name='noisemaxmessagepropagation'></a>**noisemaxmessagepropagation**
Noise maximum message propagation in microseconds.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1,18446744073709551615]   
*Default Value(s):* 200000   

###<a name='noisemaxsegmentduration'></a>**noisemaxsegmentduration**
Noise maximum segment duration in microseconds.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1,18446744073709551615]   
*Default Value(s):* 1000000   

###<a name='noisemaxsegmentoffset'></a>**noisemaxsegmentoffset**
Noise maximum segment offset in microseconds.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1,18446744073709551615]   
*Default Value(s):* 300000   

###<a name='noisemode'></a>**noisemode**
Defines the noise processing mode of operation: none, all or outofband.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Default Value(s):* all   
*Regex:* ^(none|all|outofband)$   

###<a name='propagationmodel'></a>**propagationmodel**
Defines the pathloss mode of operation: precomputed, 2ray or freespace.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Default Value(s):* precomputed   
*Regex:* ^(precomputed|2ray|freespace)$   

###<a name='subid'></a>**subid**
Defines the emulator PHY subid used by multiple NEM definitions. Once instantiated, these NEMs may be using the same frequency. In order to differentiate between emulator PHY instances for different waveforms, the subid is used as part of the unique waveform identifying tuple: PHY Layer Registration Id, emulator PHY subid and packet center frequency.

*Type:* uint16   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   

###<a name='systemnoisefigure'></a>**systemnoisefigure**
Defines the system noise figure in dB and is used to determine the receiver sensitivity.

*Type:* double   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [-DOUBLE_MAX,DOUBLE_MAX]   
*Default Value(s):* 4.000000   

###<a name='timesyncthreshold'></a>**timesyncthreshold**
Defines the time sync detection threshold in microseconds. If a received OTA message is more than this threshold, the message reception time will be used as the source transmission time instead of the time contained in the Common PHY Header. This allows the emulator to be used across distributed nodes without time sync.

*Type:* uint64   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1,18446744073709551615]   
*Default Value(s):* 10000   

###<a name='txpower'></a>**txpower**
Defines the transmit power in dBm.

*Type:* double   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [-DOUBLE_MAX,DOUBLE_MAX]   
*Default Value(s):* 0.000000   


---
##<a name='Example XML'></a>Example XML

Emulator physical layer configuration can be embedded directly in your NEM definition. There is no need to specify a *definition* attribute in this case.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nem SYSTEM "file:///usr/share/emane/dtd/nem.dtd">
<nem>
  <mac definition="rfpipemac.xml"/>
  <phy>
    <param name="fixedantennagain"         value="0.0"/>
    <param name="fixedantennagainenable"   value="on"/>
    <param name="bandwidth"                value="1M"/>
    <param name="noisemode"                value="none"/>
    <param name="propagationmodel"         value="precomputed"/>
    <param name="systemnoisefigure"        value="4.0"/>
    <param name="subid"                    value="2"/>
    <param name="txpower"                  value="0.0"/>
  </phy>
  <transport definition="transvirtual.xml"/>
</nem>
```
You can also specify physical layer configuration indirectly by pointing to a phy XML file.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nem SYSTEM "file:///usr/share/emane/dtd/nem.dtd">
<nem>
  <mac definition="rfpipemac.xml"/>
  <phy definition="emanephy.xml"/>
  <transport definition="transvirtual.xml"/>
</nem>
```
This indirection allows you to reuse the bulk of your physical layer definition and override certain values where appropriate.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE phy SYSTEM "file:///usr/share/emane/dtd/phy.dtd">
<phy>
    <param name="fixedantennagain"         value="0.0"/>
    <param name="fixedantennagainenable"   value="on"/>
    <param name="bandwidth"                value="1M"/>
    <param name="noisemode"                value="none"/>
    <param name="propagationmodel"         value="precomputed"/>
    <param name="systemnoisefigure"        value="4.0"/>
    <param name="subid"                    value="2"/>
    <param name="txpower"                  value="0.0"/>
</phy>
```
For example if you want another NEM defintion with a different *systemnoisefigure* you could do the following:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nem SYSTEM "file:///usr/share/emane/dtd/nem.dtd">
<nem>
  <mac definition="rfpipemac.xml"/>
  <phy definition="emanephy.xml">
    <param name="systemnoisefigure"        value="4.9"/>
  </phy>
  <transport definition="transvirtual.xml"/>
</nem>
```

---
##<a name='Statistics'></a>Available Statistics
The below statistics can be accessed using *emanesh*.

Name|Type|Clearable|Description
:--|:--:|:--:|:--
|avgDownstreamPacketSizeBroadcastGenerated0|float|yes|Average layer generated downstream broadcast packet size|
|avgDownstreamPacketSizeBroadcastRx0|float|yes|Average downstream broadcast packet size received|
|avgDownstreamPacketSizeBroadcastTx0|float|yes|Average downstream broadcast packet size transmitted|
|avgDownstreamPacketSizeGenerated0|float|yes|Average layer generated downstream packet size|
|avgDownstreamPacketSizeRx0|float|yes|Average downstream packet size received|
|avgDownstreamPacketSizeTx0|float|yes|Average downstream packet size transmitted|
|avgDownstreamPacketSizeUnicastGenerated0|float|yes|Average layer generated downstream unicast packet size|
|avgDownstreamPacketSizeUnicastRx0|float|yes|Average downstream unicast packet size received|
|avgDownstreamPacketSizeUnicastTx0|float|yes|Average downstream unicast packet size transmitted|
|avgDownstreamProcessingDelay0|float|yes|Average downstream processing delay|
|avgProcessAPIQueueDepth|double|yes|Average API queue depth for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent.|
|avgProcessAPIQueueWait|double|yes|Average API queue wait for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent in microseconds.|
|avgTimedEventLatency|double|yes||
|avgTimedEventLatencyRatio|double|yes|Average ratio of the delta between the scheduled timer expiration and the actual firing over the requested duration. An average ratio approaching 1 indicates that timer latencies are large in comparison to the requested durations.|
|avgUpstreamPacketSizeBroadcastRx0|float|yes|Average upstream broadcast packet size received|
|avgUpstreamPacketSizeBroadcastTx0|float|yes|Average upstream broadcast packet size transmitted|
|avgUpstreamPacketSizeRx0|float|yes|Average upstream packet size received|
|avgUpstreamPacketSizeTx0|float|yes|Average upstream packet size|
|avgUpstreamPacketSizeUnicastRx0|float|yes|Average upstream unicast packet size received|
|avgUpstreamPacketSizeUnicastTx0|float|yes|Average upstream unicast packet size transmitted|
|avgUpstreamProcessingDelay0|float|yes|Average upstream processing delay|
|numDownstreamBytesBroadcastGenerated0|uint64|yes|Number of layer generated downstream broadcast bytes|
|numDownstreamBytesBroadcastRx0|uint64|yes|Number of downstream broadcast bytes received|
|numDownstreamBytesBroadcastTx0|uint64|yes|Number of downstream broadcast bytes transmitted|
|numDownstreamBytesGenerated0|uint64|yes|Number of layer generated downstream bytes|
|numDownstreamBytesRx0|uint64|yes|Number of downstream bytes received|
|numDownstreamBytesTx0|uint64|yes|Number of downstream bytes transmitted|
|numDownstreamBytesUnicastGenerated0|uint64|yes|Number of layer generated downstream unicast bytes|
|numDownstreamBytesUnicastRx0|uint64|yes|Number of downstream unicast bytes received|
|numDownstreamBytesUnicastTx0|uint64|yes|Number of downstream unicast bytes transmitted|
|numDownstreamPacketsBroadcastDrop0|uint64|yes|Number of downstream broadcast packets dropped|
|numDownstreamPacketsBroadcastGenerated0|uint64|yes|Number of layer generated downstream broadcast packets|
|numDownstreamPacketsBroadcastRx0|uint64|yes|Number of downstream broadcast packets received|
|numDownstreamPacketsBroadcastTx0|uint64|yes|Number of downstream broadcast packets transmitted|
|numDownstreamPacketsDrop0|uint64|yes|number of downstream packets dropped|
|numDownstreamPacketsGenerated0|uint64|yes|Number of layer generated downstream packets|
|numDownstreamPacketsRx0|uint64|yes|Number of downstream packets received|
|numDownstreamPacketsTx0|uint64|yes|Number of downstream packets transmitted|
|numDownstreamPacketsUnicastDrop0|uint64|yes|Number of downstream unicast packets dropped|
|numDownstreamPacketsUnicastGenerated0|uint64|yes|Number of layer generated downstream unicast packets|
|numDownstreamPacketsUnicastRx0|uint64|yes|Number of downstream unicast packets received|
|numDownstreamPacketsUnicastTx0|uint64|yes|Number of downstream unicast packets transmitted|
|numDownstreamProcessingDelay0|uint64|yes||
|numUpstreamBytesBroadcastRx0|uint64|yes|Number of upstream broadcast bytes received|
|numUpstreamBytesBroadcastTx0|uint64|yes|Number of updtream broadcast bytes transmitted|
|numUpstreamBytesRx0|uint64|yes|Number of upstream bytes received|
|numUpstreamBytesTx0|uint64|yes|Number of upstream bytes transmitted|
|numUpstreamBytesUnicastRx0|uint64|yes|Number upstream unicast bytes received|
|numUpstreamBytesUnicastTx0|uint64|yes|Number of upstream unicast bytes transmitted|
|numUpstreamPacketsBroadcastDrop0|uint64|yes|Number of upstream broadcast packets dropped|
|numUpstreamPacketsBroadcastRx0|uint64|yes|Number of upstream broadcast packets received|
|numUpstreamPacketsBroadcastTx0|uint64|yes|Number of upstream broadcast packets transmitted|
|numUpstreamPacketsDrop0|uint64|yes|Number upstream packets droppped|
|numUpstreamPacketsRx0|uint64|yes|Number of upstream packets received|
|numUpstreamPacketsTx0|uint64|yes|Number of upstream packets transmitted|
|numUpstreamPacketsUnicastDrop0|uint64|yes|Number of upstream unicast packets dropped|
|numUpstreamPacketsUnicastRx0|uint64|yes|Number upstream unicast packets received|
|numUpstreamPacketsUnicastTx0|uint64|yes|Number of upstream unicast packets transmitted|
|numUpstreamProcessingDelay0|uint64|yes||
|processedConfiguration|uint64|yes||
|processedDownstreamControl|uint64|yes||
|processedDownstreamPackets|uint64|yes||
|processedEvents|uint64|yes||
|processedTimedEvents|uint64|yes||
|processedUpstreamControl|uint64|yes||
|processedUpstreamPackets|uint64|yes||

---
##<a name='Statistic Tables'></a>Statistic Tables
The below statistics can be accessed using *emanesh*.

Name|Clearable|Description
:--|:--:|:--
AntennaProfileEventInfoTable|no|Shows the antenna profile information received
BroadcastPacketAcceptTable0|yes|Broadcast packets accepted
BroadcastPacketDropTable0|yes|Broadcast packets dropped by reason code
EventReceptionTable|yes|Received event counts
LocationEventInfoTable|no|Shows the location event information received
PathlossEventInfoTable|no|Shows the precomputed pathloss information received
UnicastPacketAcceptTable0|yes|Unicast packets accepted
UnicastPacketDropTable0|yes|Unicast packets dropped by reason code

