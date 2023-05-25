## Evidence of progress

### May 10th 
####  Research notes on Radar 
https://www.ti.com/lit/an/swra553a/swra553a.pdf?ts=1683612950390&ref_url=https%253A%252F%252Fwww.google.com%252F
- FMWC Radar sensors (Frequency Modulated Continuous Wave) -> Range Requirement, Range resolution, max velocity requirement, sensor field of view
- TX signal is a tone with its frequency changing linearly with time. The sweep in frequency is a chirp. (A set of chirps is a Frame)
- Parameters for a chirp frame -> frequency slope, bandwidth
- Maximum range 
	- Modifying the slope of the transmitted chirp changes the Maximum bandwidth 
-  Range resolution :
	- Modifying the Sweep of the bandwidth of the chirp (helps to detect close objects)
	-Velocity resolution 
		- Increase the number of chirps per frame (200 ish could be good )
- Angular Resolution 
	- Improved using multiple receivers 


**Area Scanner Chirp Configurations**
https://www.ti.com/lit/ug/tiduei1c/tiduei1c.pdf?ts=1683674448497&ref_url=https%253A%252F%252Fwww.ti.com%252Fsitesearch%252Fen-us%252Fdocs%252Funiversalsearch.tsp%253FlangPref%253Den-US%2526searchTerm%253D3d%2Bpoint%2Bcloud%2Bmmwave%2526nr%253D1396]]

**Area Scanner Additional Info**
Range of 0 m to 10 m 
- An azimuth field of view (FOV) up to 120° if using the IWR6843ISK –
- A 130° FOV in both azimuth and elevation if using the IWR6843AOP (FoV) means these parameters 
-CFAR 
- Constant false alarm rate (CFAR) detection refers to **a common form of the adaptive algorithm used in radar systems to detect target returns against a background of noise, clutter, and interference**.

**Cloud point detection Results and Parameters**

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8512341/

(High Sweep Bandwidth = good range resolution )


## Testing 
### Initial Stages 

3d Scatter plot with 5 second sample time for point clouds, 
the two large clusters are two individuals one person sitting and the other standing 
The other data must be noise

<img width="293" alt="imagetest1" src="https://github.com/richapat4/CSSE4011/assets/88353648/2a0c6c66-dece-4697-a37d-b27b86e2cdb8">

- Two people a meter distance apart
- SNR to 20db -> this improved results 
<img width="287" alt="imageTest2" src="https://github.com/richapat4/CSSE4011/assets/88353648/f2841ccc-8412-4651-a474-8005c8c86e01">

- Taken with two people in about a meter distance apart
- (100 samples of data were taken for this test for 5 seconds) 
- Produced this result for two people in a room -> plot range is automatic

<img width="287" alt="imageTest3" src="https://github.com/richapat4/CSSE4011/assets/88353648/72eedc1e-393c-46db-bf10-b35b9af57768">

- Taken with a person standing 4 meters away, can see noise again ramps up 
<img width="277" alt="imageTest4" src="https://github.com/richapat4/CSSE4011/assets/88353648/6f2e712d-04f7-43f9-8c80-382f676641cb">

**Config File**
Config File to achieve this (cFar changed to 20dB)
- 192 chirps per frame
- Chirp sample rate 112 
<img width="291" alt="imageTest5" src="https://github.com/richapat4/CSSE4011/assets/88353648/3de22cfe-3923-476d-9109-a22db94a72b0">



## May 12th 

### DBSCAN Clustering Algorithm 

- Density Based Clustering was implemented using the sklearn DBSCAN library
- This is because it provides the clustered values and conducts a level of filtering 
- The cluster values can then be averaged to provide the centre point of the clusters

### Initial Testing
- Data was stored in a CSV, which sampled point cloud data every second 
- This was conducted as a live updating GUI was still within the prototyping stages

### Configuration File Changes 
- The Configuration file was changed to remove 'Peak Range Grouping' which clustered neighboring points into a single point. 
This results in fewer sample points for the DBSCAN algorithm. 
```
 for i in range(1,MAX_CSVS,1):
        print("iterating over csv {0}".format(i))

        df = pd.read_csv('Data_{}.csv'.format(i))
        df = df.drop(df.index[0])
        
        # Scale the data over a standard distribution
        X = StandardScaler().fit_transform(df)

        # Take the x, y, z columns
        data = df.loc[:,'X':'Z']

        # Create a db clustering algorithm
        db = DBSCAN(eps=0.8, min_samples=20).fit(data)
        labels = db.labels_ 

        # What shape is the dictionary in that allows it to be accessed this way?
        n_clusters_ = len(set(labels)) - (1 if -1 in labels else 0)
        n_noise_ = list(labels).count(-1)
        center_points = []

        for cluster_label in range(n_clusters_):

            # Iterate through, assign each point to a cluster and find the center point of each
            cluster_points = data[labels == cluster_label]
            center_point = np.mean(cluster_points, axis=0)
            center_points.append(center_point)
```
**Example CSV input for 1-second input** 
```
X, Y, Z, Velocity
0,0.0,0.0,0.0,2.0
1,0.44500240683555603,0.8239845633506775,0.15577495098114014,0.07578357309103012
2,0.8710510730743408,3.8761937618255615,0.26888519525527954,-0.606268584728241
3,0.7268372774124146,3.8030033111572266,0.1893661767244339,-0.5304850339889526
4,0.6798648238182068,0.4353370666503906,-0.32490071654319763,-0.45470142364501953
5,1.1405247449874878,4.404608726501465,0.33372390270233154,-0.3789178729057312
6,1.1141542196273804,4.293895721435547,0.42726069688796997,-0.22735071182250977
7,0.5043360590934753,0.8038733601570129,0.02600623294711113,-0.07578357309103012
8,0.44500240683555603,0.8379519581794739,0.03244999051094055,0.07578357309103012
9,0.7095316648483276,0.7950148582458496,-0.18300358951091766,0.07578357309103012
10,0.6386609077453613,0.37375327944755554,-0.3474247455596924,-0.5304850339889526
11,1.127339482307434,4.360456943511963,0.22322025895118713,-0.3789178729057312
12,1.5500917434692383,4.226063251495361,0.26816654205322266,-0.22735071182250977
13,0.4746692478656769,0.8214017748832703,0.035096120089292526,-0.07578357309103012
14,0.43264123797416687,0.8078084588050842,0.11016764491796494,0.07578357309103012
15,0.6757444143295288,0.8325138688087463,-0.13879576325416565,0.075783573091
```

### Results 
- The DBSCAN algorithm is successful in identifying cluster points with a minimum of 20 samples and an epsilon of 0.5. Further, tuning will be required
- Currently, the update rate is quite slow as a sample of data is being taken every second


<img src="https://github.com/richapat4/CSSE4011/assets/88353648/2a0c9509-db0c-4182-8f37-b0379639c117" width="200">

<img src="https://github.com/richapat4/CSSE4011/assets/88353648/f23d5ca7-14aa-4adf-9a99-ffd0f34119d8" width="200">

<img src="https://github.com/richapat4/CSSE4011/assets/88353648/7529d230-3c54-4dbe-a1f9-5c7d3b1c1eef" width="200">

<img src="https://github.com/richapat4/CSSE4011/assets/88353648/06c9d126-95c5-4fb4-9289-053d1aedc020" width="200">



## May 17th 

### Real-time Plot
- A Real-time plot of cluster centers was integrated with the DB scan algorithm and 3D bounding boxes 
- The real-time plot was achieved using the mathFuncAnimate. 

### Issues 
- The real-time plot currently only plots the last cluster value and requires modifications in order to show values for all clusters. 

``` 
    def thread_plot(self,frame):

        # while(1)
        separated_clusters = self.controller.separated_clusters
        centre_points = self.controller.cluster_points

        if separated_clusters is not None and centre_points is not None:
            
            print(separated_clusters)
            
            #### Do all the plotting
            for cluster in separated_clusters:
                df = cluster.drop(cluster.index[0])

                x = df['X'].values
                y = df['Y'].values
                z = df['Z'].values

                data = np.vstack([x, y, z])
                # print(data)

                xmin, xmax, ymin, ymax, zmin, zmax = np.min(data[0, :]), np.max(data[0, :]), np.min(
                    data[1, :]), np.max(data[1, :]), np.min(data[2, :]), np.max(
                    data[2, :])

                self.scatter._offsets3D(data[0, :], data[1, :], data[2, :], label="centered data")

                self.draw3DRectangle(xmin, ymin, zmin, xmax, ymax, zmax):

                # self.draw3DRectangle(xmin, ymin, zmin, xmax, ymax, zmax)
                self.ax.set_title("Frame{}".format(frame))

        return self.scatter

    def animate(self):
        ani = animation.FuncAnimation(self.fig,self.thread_plot, interval = 1000, cache_frame_data=False)
        plt.show()
```

### Results 
<img src="https://github.com/richapat4/CSSE4011/assets/88353648/fbde8131-4ae4-48ef-881c-ab5c6f95c02c" width="400">

## May 18th 
### Kalman Filter 
- It was devised to potentially remove noise points and provide a smooth tracking of the object a Kalman filter could be implemented by taking in the Centre Cluster point. 
- The Kalman Filter would be implemented using the constant velocity model, using x,y, and z displacement values to provide an accurate state prediction of the next state of the object. 


<img width="300" alt="KalmanFilter ARg" src="https://github.com/richapat4/CSSE4011/assets/88353648/02729c3b-768a-46ad-8b5a-ee37a70a7370">

Reference : https://machinelearningspace.com/2d-object-tracking-using-kalman-filter/

``` 
import numpy as np
from filterpy.kalman import KalmanFilter
import matplotlib.pyplot as plt

f = KalmanFilter(6, 3) 

f.x = np.array([0., 0., 0., 0., 0., 0.]) # STATE Vector x, y, z, 

# state matrix based on equations of motion for x,y,z

# A = np.array([[1, 0, 0, dt, 0, 0],
#               [0, 1, 0, 0, dt, 0],
#               [0, 0, 1, 0, 0, dt],
#               [0, 0, 0, 1, 0, 0],
#               [0, 0, 0, 0, 1, 0],
#               [0, 0, 0, 0, 0, 1]])

f.F = np.asarray(
    [
        [1., 0., 0., 1., 0., 0.],
        [0., 1., 0., 0., 1., 0.],
        [0., 0., 1., 0., 0., 1.],
        [0., 0., 0., 1., 0., 0.],
        [0., 0., 0., 0., 1., 0.],
        [0., 0., 0., 0., 0., 1.]
    ]
)

#x,y,z position outputs
f.H = np.array([
    [1., 0., 0., 0., 0., 0.],
    [0., 1., 0., 0., 0., 0.],
    [0., 0., 1., 0., 0., 0.]
])

f.R = 5 * np.eye(3) #

``` 


## Gaussian 2D Kernel 
- An additional method was explored using a Gaussian Kernel
- A 2-dimensional Gaussian Kernel was also constructed in order to 
-  The scipy.ndimage  gaussian_filter library was used as it's a multi-dimensional filter that takes 1D convolutions for each axis. 
- Here we apply a the Gaussian Kernel before parsing this into the DBSCAN algorithm 

``` 
data = testData.copy()
            data = data.dropna()
            x = data['X']
            y = data['Y']
            data = np.vstack((x, y))

            smoothed_data = gaussian_filter(data, sigma=SIGMA)

            x = smoothed_data[0,:]
            y = smoothed_data[1,:]

            smoothed_data = pd.DataFrame({'X': x, 'Y': y})

            # Create a db clustering algorithm
            db = DBSCAN(eps=EPSILON, min_samples=MIN_SAMPLES).fit(smoothed_data)
            labels = db.labels_ 

``` 

## May 20th
- It was evaluated that the update rate was in fact introducing more unnecessary noise as storing previous points would result in in accurate tracking of targets. 
- As a result a data queue was implemented of size 10 that parsed in an updating data frame with the number of detected objects.


``` 
                    for objectNum in range(numDetectedObj):
                        # entry = {}
                        
                        # Read the data for each object
                        x[objectNum] = self.byte_buffer[idX:idX + 4].view(dtype=np.float32)
                        idX += 4
                        y[objectNum] = self.byte_buffer[idX:idX + 4].view(dtype=np.float32)
                        idX += 4
                        z[objectNum] = self.byte_buffer[idX:idX + 4].view(dtype=np.float32)
                        idX += 4
                        velocity[objectNum] = self.byte_buffer[idX:idX + 4].view(dtype=np.float32)
                        idX += 4
                
                    # Store the data in the detObj dictionary
                    detObj = {"numObj": numDetectedObj, "x": x, "y": y, "z": z, "velocity":velocity}
                    
                    self.testData = pd.DataFrame({"X":x, "Y":y , "Z":z , "Velocity": velocity})
                    self.dataQueue.put(self.testData)
```

## May 22nd 
- The final algorithm's utilised were the DBSCAN Algorithm and the Gaussian Kernel filter where a radius variable was introduced. The radius variable controls the size of the Gaussian Kernel based on this equation.  

Gaussian Kernel = 2*radius + 1. Additionally the Sigma value controls the smoothing effect of the Gaussian Kernel.  
<img src="https://github.com/richapat4/CSSE4011/assets/88353648/93f46366-4cd5-4703-8a8a-b05549129f95" width="400">

## May 25th
- Apply Kalman filter for center point tracking
- Add additional GUI for object tracking
<img src="https://github.com/richapat4/CSSE4011/assets/132624695/ca4126ec-9f12-4f77-817f-ed84ef8c767e" width="600">

## Final Result
Kalman filter to predict and track the human in the room, Hungarian Algorithm to assign tracking ID's to cluster centres.
- Human activity is detected and tracking the movement
- mmW radar sampling rate of 10Hz, Dashboard latency of 10Hz, GUI latency of 10Hz
- GUI displays cluster, trace, occupancy count and bounding boxes
- Dashboard displays occupancy count and historical data. 

<img src="https://github.com/richapat4/CSSE4011/assets/91168723/561075b1-fa91-444a-be2b-d3a6ac8d344b" width="600">
<img width="600" alt="Dashboard" src="https://github.com/richapat4/CSSE4011/assets/91168723/9b5128ca-50d1-491b-b774-abfb65d061b3">

...