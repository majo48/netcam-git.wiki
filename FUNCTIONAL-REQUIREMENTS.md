Here I have organized the functional requirements for this project by system features, e.g. the major services provided by the product. This is a informal and verbose description of features. Each feature has a unique keyword (CAPITALIZED) which can be referenced in the application's code.  

# General 
* NVRCCTV: The system can be described as a NVR (network video recorder) or a CCTV (closed circuit television).
* NOTALARM: The system is definitely not an alarm system, any exceptions see [Notifications].
* AUTOMATED: The system shall run automatically (24/7), without any actions needed by users or admins.

# Scope
* ONEHOME: The system is restricted to one location only, our home.
* OUTSIDE: The video information is restricted to the outside of our house.
* SWISSLAW: The privacy of third parties is protected by Swiss law, see https://www.edoeb.admin.ch/edoeb/de/home/datenschutz/dokumentation/merkblaetter/videoueberwachung-durch-private-personen.html 
* SIGNS: In order for videos to be recognized as valid proof by the law, the making/taking of videos must be advertised to third parties (crooks) with signs. Absurd, but that's how it is with privacy laws in Switzerland: too many lawyers in parliament protecting future clients instead of voters.

# Notifications
* EVENTS: All events (videoclips) shall be logged locally (server) and remotely (cloud).
* MONITOR: The local server, cameras, alarm systems and network (WIFI) shall be monitored locally and in the cloud.
* WARNINGS: The 'admin' role shall receive PUSH messages for all events which indicate:
  * TAMPERING: The security camera(s) is(are) being tampered with.
  * SERVICEDOWN: Any services being monitored are down (or up again).
  * EXCEPTIONS: The software has encountered an exceptions.
  * OTHERS: Any other critical events or monitoring information, which indicate that a subsystem is down.
   
# Cameras
* SUPPLIERS: Most suppliers of high quality security cameras are based in China.
  * ACTI: Makes some nice cameras, however with a low resolution for low priced cameras (based in Taiwan).
  * TRENDNET: Makes some nice cameras, however their software is years behind other suppliers (based in USA). 
  * ABUS: Makes some nice cameras, however these seem not to be NDAA compliant (based in Germany).
  * ANNKE: By InkoVision, makes a perfect 8MP camera for about 30% of the price of all competitors. This is a subsidiary of HikVision (based in China). 
* BESTPRICE: Buy the best you can afford, currently this is ANNKE (see above): ONVIF compliant, uses HikVision Software, heed NDAA.
* SANDBOX: The network cameras are in a separate network (172.16.x.x), behind a router, connected to the local server only (rules). 

# Local Server
* HW: Use a small sized, quad core home server with one LAN connector (192.168.x.x).
* OS: Use Ubuntu 20.04, which has LTS of 5 years.
* APP: Build app with Python, Opencv, Flask, Threads etc.
  * VMWARE: Build application on virtual server (Fusion Player 12, free on Mac). 
  * VIDOBJS: Save video objects if motion is detected:
    * LEADIN: record 1 second of video, before the first motion is detected.
    * LEADOUT: record 5 seconds of video, after last motion is detected.
    * CHUNKS: record 15 seconds of video, then save video to memory.
    * STREAM: a video clip is a sequence of uninterrupted video chunks.
    * VIDUPLOAD: Chunks are immediately uploaded to the cloud (queued).
      * VIDOBJFOLDER: Videos are stored in folders VIDOBJ.yyyy.mm.dd, one folder for each day, for all video objects of that day.
      * VIDOBJFILE: Videos are stored in files VIDOBJ.nnn.idx, where 'nnn' is integer number of stream, where 'idx' is integer number of the chunk.
  * STATUSOBJ: The status object is created/refreshed periodically
    * STATI: Status object is a collection of OK/NOK stati of network objects
    * STATUPLOAD: Status objects are stored locally and immediately uploaded to the cloud
  * LOGOBJS: Save logs of all events to local memory, one logfile for each day STATUSOBJ.yyyy.mm.dd.
    * LOGUPLOAD: Log objects are immediately uploaded to the cloud.
  * WEBSERVER: View video information in the local network
    * WEBUSER: Any user with access to local network can read all webpages.
      * CURRENT: Choose and view the current feed from any attached camera.
      * TILEDVIEW: View all attached cameras in a tiled current view.
      * DAILYCLIPS: Choose and view all videos stored today (1 day).
      * WEEKLYCLIPS: Choose and view all videos stored last week (7 days).
      * MONTHLYCLIPS: Choose and view all videos stored last month (31 days).
   * BROWSERS: Must be compatible with Firefox, Chrome and Safari browsers on Mac, Windows, iPhone or iPad.

# Cloud
* OBJECTSTORAGE: S3 Object Storage
  * CONTABO: S3-Compatible Object Storage, €2.49 / 250 GB/month. 
  * AWS: S3 Object Storage, €3.00 up to €6.00 / 250 GB/month.

# Communication protocols
* RTSP: Real Time Streaming Protocoll between local server and cameras.
* HTTPS: HyperText Transmission Protocoll between local server and users in the local network.
* AWSS3: Amazon Web Services S3 storage protocol between local server and the cloud.

# iPhone
* PUSHMSGS: Push messages from the local server.
* AMAZONSNS: Push messages from the AWS S3 provider.