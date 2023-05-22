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



## May 11th 

### DBSCAN Clustering Algorithm 

- DB Clustering was implemented using the sklearn DBSCAN library
- Data was stored in a CSV, which sampled point cloud data every second 
- This was conducted as a live updating GUI was still within the prototyping stages

### Configuration File Changes 
- The Configuration file was changed to remove 'Peak Range Grouping' which clustered neighboring points into a single point. 
This results in less sample points for the DBSCAN algorithm. 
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

            # Iterate through, assign each point to a cluster and find the centre point of each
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

## Output 





## Final outcomes
...