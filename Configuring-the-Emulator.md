## <a name='Contents'></a>Contents
* [Configuration Parameters](#Configuration Parameters)

---
##<a name='Configuration Parameters'></a>Configuration Parameters
The following configuration parameters are available to tailor layer functionality:
* [antennaprofilemanifesturi](\#antennaprofilemanifesturi)
* [controlportendpoint](\#controlportendpoint)
* [eventservicedevice](\#eventservicedevice)
* [eventservicegroup](\#eventservicegroup)
* [eventservicettl](\#eventservicettl)
* [otamanagerchannelenable](\#otamanagerchannelenable)
* [otamanagerdevice](\#otamanagerdevice)
* [otamanagergroup](\#otamanagergroup)
* [otamanagerloopback](\#otamanagerloopback)
* [otamanagerttl](\#otamanagerttl)

###<a name='antennaprofilemanifesturi'></a>**antennaprofilemanifesturi**
Absolute URI of the antenna profile manifest to load. The antenna profile manifest contains a list of antenna profile entries. Each entry contains a unique profile identifier, an antenna pattern URI and an antenna blockage URI. This parameter is required when antennaprofileenable is on or if any other NEM participating in the emulation has antennaprofileenable set on, even in the case where antennaprofileenable is off locally.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

###<a name='controlportendpoint'></a>**controlportendpoint**
IPv4 or IPv6 control port endpoint.

*Type:* inetaddr   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1]   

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

###<a name='otamanagerchannelenable'></a>**otamanagerchannelenable**
Enable OTA channel multicast communication.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* yes   

###<a name='otamanagerdevice'></a>**otamanagerdevice**
Device to associate with the OTA channel multicast endpoint.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

###<a name='otamanagergroup'></a>**otamanagergroup**
IPv4 or IPv6 Event Service OTA channel endpoint.

*Type:* inetaddr   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

###<a name='otamanagerloopback'></a>**otamanagerloopback**
Enable multicast loopback on the OTA channel multicast channel.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   

###<a name='otamanagerttl'></a>**otamanagerttl**
OTA channel multicast message TTL.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 1   






