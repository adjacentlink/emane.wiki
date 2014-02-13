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
* [gpsdconnectionenabled](\#gpsdconnectionenabled)
* [gpsdcontrolsocket](\#gpsdcontrolsocket)
* [pseudoterminalfile](\#pseudoterminalfile)

###<a name='gpsdconnectionenabled'></a>**gpsdconnectionenabled**
Enable active connection to GPSd.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   

###<a name='gpsdcontrolsocket'></a>**gpsdcontrolsocket**
GPSd Control Socket.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Default Value(s):* /tmp/gpsd.control   

###<a name='pseudoterminalfile'></a>**pseudoterminalfile**
File to write the name of the created pseudo term.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Default Value(s):* /tmp/gpsdlocation.pty   


---
##<a name='Example XML'></a>Example XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE eventagent SYSTEM "file:///usr/share/emane/dtd/eventagent.dtd">
<eventagent library="gpsdlocationagent">
  <param name="gpsdconnectionenabled" value="no"/>
  <param name="pseudoterminalfile" value="/var/lib/gps.pty"/>
</eventagent>
```


---
##<a name='Statistics'></a>Available Statistics
The below statistics can be accessed using *emanesh*.

Name|Type|Clearable|Description
:--|:--:|:--:|:--
|avgProcessAPIQueueDepth|double|yes|Average API queue depth for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent.|
|avgProcessAPIQueueWait|double|yes|Average API queue wait for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent in microseconds.|
|avgTimedEventLatency|double|yes||
|avgTimedEventLatencyRatio|double|yes|Average ratio of the delta between the scheduled timer expiration and the actual firing over the requested duration. An average ratio approaching 1 indicates that timer latencies are large in comparison to the requested durations.|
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
EventReceptionTable|yes|Received event counts

