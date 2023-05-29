# Project Name: Indoor Room Occupancy with mmW Radar Tracking
## Short name: Frigg-Indigo

### Team Members
#### Richa Patel. 
My roles involve assisting with tuning and interfacing of the AWR1843BOOST module. This involves retrieving the UART data and verifying the outputsm Along with fine tuning configuration parameters to retrieve the highest resolution outputs. Assisting in developing a real time DBSCAN clustering algorithm and integration with the local PC viewer.

#### David Gaul. 
    

David has several roles in the team. For the milestone, he must first create the project overview for the wireless network communication and IoT protocols. He must discuss, in detail, the protocols use, the data rate required and include accompanying message protocol diagrams. Next, he will be working with Richa to configure and run the AWR1843Boost for human occupancy detection. Together they must download and configure the necessary software, locate binary flashing files and have the system ready for booting with Gabby and Haemin’s configuration files. Once that has been achieved and receiving of data is complete, he will then be focusing on parsing data, storing it on InfluxDB and viewing the output through Grafana. He will use USB-serial and FluxQL protocols to achieve this. Following this, he will commence working on the software side, providing assistance with developing a GUI whilst maintaining an advisory role on the machine learning aspects of the project.

Also as elected fearless leader, it is David’s job to enforce team happiness, compliance and settle disputes. 


#### Haemin Kim. 
I am responsible for developing the local GUI on the PC that displays the current room occupancy count and provides visual representation of the detected human's location, working with Gabrielle. 

#### Gabrielle Wehr. 
My responsibilities included researching and providing assistance with the configuration parameters of the Radar, working with Haemin to set up the local PC viewer of the real-time output of the room occupancy, and helping with setting up a Kalman filter. The GUI involved plotting the detected points, colour-distinguishing between the identified clusters and displaying centre-points and a bounding box around the clusters.

Team Photo:  
<img width="600" alt="TeamPhoto" src="https://user-images.githubusercontent.com/91168723/237270009-101490c1-09f0-40d2-9f75-2bca4d82d16b.jpg">


## Project and Scenario Description:
The project aims to develop a system that can accurately detect and track the number of occupants in a room using mmW radar technology. The system will be interfaced with different devices such as ESP32, STM32 Discovery, Jetson Nano/NX, or Linux/windows-based PCs. A system that uses machine learning algorithms will be developed to provide real-time information of indoor room occupancy.
The system will also relay the information back to an online dashboard accessible via a web browser or mobile app. The online dashboard will display the real-time occupancy count, historical data, and other analytics, such as average occupancy, peak occupancy, and occupancy trends. The mmW radar system used in this project is the AWR1843, and the system will be evaluated based on various technical and non-technical KPIs, such as accuracy, latency, scalability, resolution, and durability. 


## KPIs:
- Occupancy - Based on activity
The scope of this project will include predicting the occupancy count of a room based on the human activity that is present. This includes walking, jumping, hand gestures and handstands.

- Latency - mmW Rader: 
 This KPI measures the time it takes for the mmW radar system to detect occupancy. A lower latency is desirable to provide real-time monitoring of room occupancy (with mmW radar sampling rate > 2Hz).

- Latency - Web dashboard: 
 This KPI measures the time it takes for the mmW radar system to detect occupancy, with an approximate update rate of 1Hz. A lower latency is desirable to provide real-time monitoring of room occupancy on the web dashboard. 

- Accuracy - Local GUI: 
 This KPI assesses the ability of the algorithm/machine learning method to interpret the mmW data and display room occupancy on the local GUI with accuracy of +-1 person. Methods of particle filtering and unsupervised learning should be employed to achieve this.

- Latency - Local GUI: 
 This KPI measures the time it takes for the system to detect occupancy. A lower latency is desirable to provide real-time monitoring of room occupancy. The final product should have a latency of > 1Hz.

- Display - Local GUI:
 The GUI should be able to display the cluster points representing every human. Furthermore, these cluster points will be bounded by boxes denoting the total space each occupant takes up. Finally, the GUI should show the occupancy count.

- Resolution: 
This KPI measures the ability of the mmW radar system to distinguish between individual occupants and objects in the room. A system with higher resolution can provide more accurate occupancy detection, especially in crowded or complex environments (with the room size of 5m x 5m or smaller). The aim of this project will be for the system to distinguish between occupants with a minimum distance of 1m between them.

## System Overview:
<img width="859" alt="SystemOverview" src="https://user-images.githubusercontent.com/88353648/236978099-de78d85f-ccc0-4101-a276-d6d868ebfc9c.png">

<img width="550" alt="SoftwareRadarOverview" src="https://user-images.githubusercontent.com/91168723/237266812-98c73cf1-4618-4ed6-a341-73c5ea3a958d.jpg">

<img width="300" alt="SoftwarePcOverview" src="https://user-images.githubusercontent.com/91168723/237266853-b21224d0-288e-4e99-aef6-e6fd50c63fac.jpg">


## Sensor Integration
The AWR1843BOOST is a 77GHz mmWave sensor. With AWR1843 being a integrated single-chip. The AWR1843 has 4 RF receive channels and 3 RF transmission channels, along with UART,SPI and I2C capabilities. The board additionally integrates 6 ADC channels, where LVDs interface can be utilised to obtain raw ADC data.  

The AWR1843 utilises a Controller Area Network interface (CAN) Bus interface, to transmit data. 

The following implementation shall utilise the AWR1843's UART transmission, which shall be directly interfaced to the PC via a USB-UART bridge.  
PC shall then communicate to the Web Server hosted on InfluxDB via FLuxQL protocols. Additionally, the number of receiver/ transmission channels can be configured where the 4/3 configuration shall be used for this project.

<img width="602" alt="AWRSensorIntegration" src="https://user-images.githubusercontent.com/88353648/236978088-97c12acf-992f-4533-9676-ed5db39e3753.png">


### Data Description

**Data Packets** 
 The CAN interface is utilized to retrieve Type-length-value (TLV) packets from the UART2 COMS port. 

<img width="241" alt="DataTypes" src="https://user-images.githubusercontent.com/88353648/236980768-b2d65c05-9490-4933-bb70-469efc291ce6.png">

Reference: https://dev.ti.com/tirex/explore/node?node=A__ADnbI7zK9bSRgZqeAxprvQ__radar_toolbox__1AslXXD__LATEST
- ***Frame Header***
	- Contains information on the Total packet length, the number of objects detected, and number of TLVs

- ***TLV Header***
	- **Type** - The types of messages within the payload 
	- **Length** - the length of the payload in bytes 
- ***Type Identifiers*** 
	- Type Identifiers range from 1 to 9. 
	- Type 1 MMWDEMO_UART_MSG_DETECTED_POINTS shall be primarily used
	- Types 2 and 3 (MMWDEMO_UART_MSG_RANGE_PROFILE  and MMWDEMO_OUTPUT_MSG_NOISE_PROFILE) may also be used in this implementation


For the number of TLVs and objects detected provided by the Frame Header, a TLV packet is sent, containing data for each of the numbers of objects detected. 


***Type 1 data format for each object detected***

<img width="556" alt="DataDescription" src="https://user-images.githubusercontent.com/88353648/236980813-02b81333-639b-43cb-8547-bbbc71855d13.png">


**Configuration Parameters** 
- The mmWave SDK 3.5 provides a Command Line Interface, which is used to set configuration parameters for the AWR1843, such as the sensor position, the output sample rate, the length of chirp signals, removal of clutter (such as still objects) and clustering of points. Along with what data types to request 
- These configuration parameters shall be investigated through testing
- The CLI Interface is accessed through the UART1 COMS Port.


## Wireless Network Communication or IoT protocols/Web dashboards

There are several important components that will serve as the anchor points for the communication systems. The serial communications will not be discussed as part of the network architecture, as they have been covered in detail in the ‘System Overview’ and ‘Sensor Integration’ parts of this report.

### CPU to InfluxDB
In order to view the output data from the mmWave system on a web dashboard, it must first be stored on a cloud database. InfluxDB has been selected for this purpose as it is a mature service that is compatible with a wide array of IoT dashboards.
InfluxDB has a uniquely devised query language called FluxQL that will be used for communications between the CPU and web database. An example of the FluxQL messaging protocol is as follows:

<img width="482" alt="flux_example" src="https://user-images.githubusercontent.com/129807530/237015470-638a0b3f-af28-469f-bdcc-1a3994666ab9.PNG">

Since FluxQL does not have a pre-determined data sending rate, it is difficult to approximate the speed with which data will be able to be stored on the cloud. The factors which determine the rate of upload from the cpu include:

* Hardware specifications and resources
* Network connection
* InfluxDB write settings
* Data format and size

It will be reasonable to assume that InfluxDB will not be able to operate fast enough to keep up with the AWR’s max data rate of 921’600 bits/s. That being said, it has been observed through testing that the sensors aren’t able to transmit information this fast, thus vastly reducing the amount of workload that InfluxDB will have to keep up with. 
To keep up with Grafana, the CPU must be able to upload to InfluxDB at a rate of 0.2Hz, or once every 5 seconds. For practical purposes, a speed of 3-4Hz will be far more desirable.  

### InfluxDB to Grafana
Grafana has been selected as the web dashboard in this project due to its compatibility with InfluxDB. Grafana is similarly capable of communicating using FluxQL protocols, and the reading of information through this method will be almost identical. 
As such, there will be no change to the messaging protocol. However, due to the refresh speed of Grafana, there are much lower sending speed requirements for this final step. Grafana’s greatest refresh rate is 0.2Hz; every 5 seconds. There is no way to exceed this hard limit.

The messaging protocols used between each of the stages, along with their data sending rate are included below:

<img width="408" alt="coms_table" src="https://user-images.githubusercontent.com/129807530/237015543-b9705336-67b0-42f3-94d6-a73cca2dad4c.PNG">

Lastly, the messaging protocol diagram, along with a visually pleasing graphical representation are as follows:

<img width="443" alt="message_protocol" src="https://user-images.githubusercontent.com/129807530/237015510-f7b78217-bbfe-4c14-a5df-024fc2367e01.PNG">

<img width="443" alt="visual_graphic" src="https://user-images.githubusercontent.com/129807530/237015527-65cfcc75-ac32-42bf-9eca-8bbcb415365f.PNG">

## Algorithms schemes used
For this project, the team use Gaussian particle filtering, DBClustering algorithm to retrieve clusters and cluster centres, Hungarian Algorithm to assign tracking ID's to cluster centres and Kalman filter in order to predict/track the number/movement of humans within a room. This occupancy detection will function by taking the input datapoints from the mmWave, transferring them into clustered groups and outputting an occupancy count from that. 

## Hungarian Algorithm 

Create a Track class which calls the Kalman Filter based on each centre cluster point by taking np.mean of each of the clusters. 
Then call the 'prediction' step on all centres and then the actual detections of the centre cluster points. Then take a distance calc to determine the distance between the prediction of each track and each of the detections 

This is used for the cost assignment. The Hungarian Algorithm assigns each centre cluster with it's associated minimum track based on a distance metric 

```
class Tracks(object):
	"""docstring for Tracks"""
	def __init__(self, detection, trackId):
		super(Tracks, self).__init__()
		self.KF = KalmanFilter()
		self.KF.predict()
		self.KF.correct(np.matrix(detection).reshape(2,1))
		self.trace = deque(maxlen=20)
		self.prediction = detection.reshape(1,2)
		self.trackId = trackId
		self.skipped_frames = 0

```

```
class Tracker(object):
	"""docstring for Tracker"""
	def __init__(self, dist_threshold, max_frame_skipped, max_trace_length):
		super(Tracker, self).__init__()
		self.dist_threshold = dist_threshold
		self.max_frame_skipped = max_frame_skipped
		self.max_trace_length = max_trace_length
		self.trackId = 0
		self.tracks = []

	def update(self, detections):
		if len(self.tracks) == 0:
			for i in range(detections.shape[0]):
				track = Tracks(detections[i], self.trackId)
				self.trackId +=1
				self.tracks.append(track)

		N = len(self.tracks)
		M = len(detections)
		cost = []
		for i in range(N):
			diff = np.linalg.norm(self.tracks[i].prediction - detections.reshape(-1,2), axis=1)
			cost.append(diff)

		cost = np.array(cost)*0.1
		row, col = linear_sum_assignment(cost)

```


A similar method is already employed on the AWR1843 firmware, but it is aimed to be done on the software side via ML, which will remove the need for data fusion and save embedded resources.

See https://github.com/mabhisharma/Multi-Object-Tracking-with-Kalman-Filter for Multi Object Tracking with Kalman-Filter reference.

<img width="443" src="https://github.com/richapat4/CSSE4011/assets/132624695/1fd6339e-72ce-46f6-ae59-982ac7787171">