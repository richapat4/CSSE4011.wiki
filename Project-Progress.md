## Evidence of progress

### May 10th 
####  Research notes on Radar 
https://www.ti.com/lit/an/swra553a/swra553a.pdf?ts=1683612950390&ref_url=https%253A%252F%252Fwww.google.com%252F
- FMWC Radar sensors (Frequency Modulated Continuous Wave) -> Range Requirment, Range resolution, max veloicuty requirement, sensor field of view
- TX signal is a tone with its frequency changing linearly with time. The sweep in frequency is a chirp. (A set of chirps is a Frame)
- Parameters for a chirp frame -> frequency slope, bandwidth
- Maximum range 
	- Modifying the slope of the transmitted chirp changes the Maximum bandwidth 
-  Range resolution :
	- Modifying the Sweep of the bandwidth of the chirp (helps detecting close objects)
	-Velocity resolution 
		- Increase the number of chirps per frame (200 ish could be good )
- Angular Resolution 
	- Improved using multiple receivers 


**Area Scanner Chirp Configurations**
https://www.ti.com/lit/ug/tiduei1c/tiduei1c.pdf?ts=1683674448497&ref_url=https%253A%252F%252Fwww.ti.com%252Fsitesearch%252Fen-us%252Fdocs%252Funiversalsearch.tsp%253FlangPref%253Den-US%2526searchTerm%253D3d%2Bpoint%2Bcloud%2Bmmwave%2526nr%253D1396]]

**Area Scanner Additional Info**
Range of 0 m to 10 m 
- An azimuthfield of view (FOV) up to 120° if using the IWR6843ISK –
- A 130° FOV in both azimuth and elevation if using the IWR6843AOP (FoV) means these parameters 
-CFAR 
- Constant false alarm rate (CFAR) detection refers to **a common form of adaptive algorithm used in radar systems to detect target returns against a background of noise, clutter and interference**.

**Cloud point detection Results and Parameters**

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8512341/

(High Sweep Bandwidth = good range resolution )


## Testing 

### May 10th 
### Initial Stages 

3d Scatter plot with 5 second sample time for point clouds , 
the two large clusters are two individuals one person sitting and the other standing 
The other data must be noise??

<img width="293" alt="imagetest1" src="https://github.com/richapat4/CSSE4011/assets/88353648/2a0c6c66-dece-4697-a37d-b27b86e2cdb8">

- Two people a meter distance apart
- SNR to 20db -> this improved results 
<img width="547" alt="imageTest2" src="https://github.com/richapat4/CSSE4011/assets/88353648/f2841ccc-8412-4651-a474-8005c8c86e01">

- Taken with two people in about a meter distance apart
- (100 samples of data were taken for this test for 5 seconds) 
- Produced this result for two people in room -> plot range is automatic

<img width="287" alt="imageTest3" src="https://github.com/richapat4/CSSE4011/assets/88353648/72eedc1e-393c-46db-bf10-b35b9af57768">

- Taken with person standing 4 metres away , can see noise again ramps up 
<img width="277" alt="imageTest4" src="https://github.com/richapat4/CSSE4011/assets/88353648/6f2e712d-04f7-43f9-8c80-382f676641cb">

**Config File**
Config File to achieve this (cFar changed to 20dB)
- 192 chirps per frame
- Chirp sample rate 112 
<img width="291" alt="imageTest5" src="https://github.com/richapat4/CSSE4011/assets/88353648/3de22cfe-3923-476d-9109-a22db94a72b0">


``` % ***************************************************************

% Created for SDK ver:03.05

% Created using Visualizer ver:3.6.0.0

% Frequency:77

% Platform:xWR18xx

% Scene Classifier:best_vel_res

% Azimuth Resolution(deg):15 + Elevation

% Range Resolution(m):0.125

% Maximum unambiguous Range(m):11.2

% Maximum Radial Velocity(m/s):1.28

% Radial velocity resolution(m/s):0.04

% Frame Duration(msec):100

% RF calibration data:None

% Range Detection Threshold (dB):15

% Doppler Detection Threshold (dB):15

% Range Peak Grouping:enabled

% Doppler Peak Grouping:enabled

% Static clutter removal:disabled

% Angle of Arrival FoV: Full FoV

% Range FoV: Full FoV

% Doppler FoV: Full FoV

% ***************************************************************

sensorStop

flushCfg

dfeDataOutputMode 1

channelCfg 15 7 0

adcCfg 2 1

adcbufCfg -1 0 1 1 1

profileCfg 0 77 240 7 20 0 0 100 1 112 9333 0 0 30

chirpCfg 0 0 0 0 0 0 0 1

chirpCfg 1 1 0 0 0 0 0 4

chirpCfg 2 2 0 0 0 0 0 2

frameCfg 0 2 64 0 100 1 0

lowPower 0 0

guiMonitor -1 1 1 0 0 0 1

cfarCfg -1 0 2 8 4 3 0 20 1

cfarCfg -1 1 0 8 4 4 1 20 1

multiObjBeamForming -1 1 0.5

clutterRemoval -1 1

calibDcRangeSig -1 0 -5 8 256

extendedMaxVelocity -1 0

lvdsStreamCfg -1 0 0 0

compRangeBiasAndRxChanPhase 0.0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0

measureRangeBiasAndRxChanPhase 0 1.5 0.2

CQRxSatMonitor 0 3 4 35 0

CQSigImgMonitor 0 55 4

analogMonitor 0 0

aoaFovCfg -1 -90 90 -90 90

cfarFovCfg -1 0 0 11.19

cfarFovCfg -1 1 -1.24 1.24

calibData 0 0 0

sensorStart ```



## Final outcomes
...