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
* [inputfile](\#inputfile)
* [loader](\#loader)

###<a name='inputfile'></a>**inputfile**
EEL Text input file.

*Type:* string   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1024]   

###<a name='loader'></a>**loader**
EEL Loader plugin.

*Type:* string   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1024]   


---
##<a name='Example XML'></a>Example XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE eventgenerator SYSTEM "file:///usr/share/emane/dtd/eventgenerator.dtd">
<eventgenerator library="eelgenerator">
  <paramlist name="inputfile">
    <item value="scenario0.eel"/>
    <item value="scenario1.eel"/>
  </paramlist>
  <paramlist name="loader">
    <item value="commeffect:eelloadercommeffect:delta"/>
    <item value="location,velocity,orientation:eelloaderlocation:delta"/>
    <item value="pathloss:eelloaderpathloss:delta"/>
    <item value="antennaprofile:eelloaderantennaprofile:delta"/>
  </paramlist>
</eventgenerator>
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

