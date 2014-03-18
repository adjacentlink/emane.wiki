## <a name='Contents'></a>Contents
* [Configuration Parameters](#Configuration Parameters)
* [Example XML](#Example XML)

---
##<a name='Configuration Parameters'></a>Configuration Parameters
The following configuration parameters are available to tailor layer functionality:
* [eventservicedevice](\#eventservicedevice)
* [eventservicegroup](\#eventservicegroup)
* [eventservicettl](\#eventservicettl)

###<a name='eventservicedevice'></a>**eventservicedevice**
Device to associate with the Event Service channel multicast endpoint.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

###<a name='eventservicegroup'></a>**eventservicegroup**
IPv4 or IPv6 Event Service channel multicast endpoint.

*Type:* inetaddr   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1]   

###<a name='eventservicettl'></a>**eventservicettl**
Device to associate with the Event Service channel multicast endpoint.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 1   


---
##<a name='Example XML'></a>Example XML
