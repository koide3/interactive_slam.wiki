In this example, we correct a distorted map with loop closing, edge refinement, and plane constraints, then merge it with another map.

Example graph files: 
  - [centrair_100_corrected.tar.gz](https://drive.google.com/open?id=1LmJyeloFGUKmLettE4uPt5wbCHP3mTSK) (18MB)
  - [centrair_101_graph.tar.gz](https://drive.google.com/open?id=1KfI_OayJgnyqE5ANGavdRZu3rPGRCqC-) (200MB)

## Index
1. [Loading Map Data](#loading)
2. [Manual Loop Closing](#manual)
3. [Automatic Loop Closing](#automatic)
4. [Edge Refinement](#refinement)
5. [Plane Constraints](#plane)
6. [Multiple Map Merging](#merge)

## Loading Map Data <a name="loading"></a>

Open "centrair_101_graph":

```
Menubar -> File -> Open -> New map -> Choose "centrair_101_graph"
```

You see a largely distorted map generated from odometry data given by LeGO-LOAM (Disable z_clipping in the Shader setting window to see the entire map). Let's correct this using several map correction features.
![Screenshot_20191029_101343 png](https://user-images.githubusercontent.com/31344317/67730818-8c927880-fa39-11e9-98af-215418654941.jpg)

## Manual Loop Closing <a name="manual"></a>

Choose two keyframes to make a loop constraint.

```
Right click a keyframe -> Loop begin -> Right click another one -> Loop end
```
![Screenshot_20191029_102002 png](https://user-images.githubusercontent.com/31344317/67731040-307c2400-fa3a-11e9-81f2-032ef2089631.jpg)

You'll see a sub-window to estimate the relative pose between the selected keyframes.

![Screenshot_20191029_102048 png](https://user-images.githubusercontent.com/31344317/67731083-5b667800-fa3a-11e9-8c2a-d3696931b204.jpg)

First, make an initial guess using FPFH-based pose estimation:
``` Auto align -> OK ```
This global registration method may fail sometimes. If it fails, align the keyframes roughly using "PX, PY, PZ, RX, RY, RZ" pose controllers. Once the keyframes are roughly aligned, perform scan matching for fine registration: ```Scan matching -> OK``` Check if the alignment is fine, and then click ```Add edge``` to add a relative pose edge to the pose graph.

Note: see PCL documentation([FPFH](http://pointclouds.org/documentation/tutorials/alignment_prerejective.php), [Registration](http://docs.pointclouds.org/1.8.1/group__registration.html)) for the details of the parameters.

Once the edge is added to the pose graph, graph optimization is performed and you'll see that the global consistency of the map is greatly improved.

![Screenshot_20191029_102105 png](https://user-images.githubusercontent.com/31344317/67731715-71753800-fa3c-11e9-8a3b-e2f5ce1e72cd.jpg)

## Automatic Loop Closing <a name="automatic"></a>

To improve the local consistency of the map (resolving doubled walls), perform automatic loop closing.
```
Menubar -> Graph -> Automatic loop detection -> Start
```
![Screenshot_20191029_102123](https://user-images.githubusercontent.com/31344317/67731827-d6309280-fa3c-11e9-8947-92cb2885d0f2.png)

During this process, keyframes are compared with their neighbor keyframes, and if they match well each other, an edge is added between them. Once all the keyframes are evaluated, press ```Stop``` to terminate the automatic loop detection. 

![Screenshot_20191029_102231 png](https://user-images.githubusercontent.com/31344317/67731932-1d1e8800-fa3d-11e9-9373-d615182cd2b8.jpg)

## Pose Edge Refinement <a name="refinement"></a>

There are still large distortion caused by some errors in odometry data. Improve the map quality by refining the relative pose constraints.

```
Menubar -> Graph -> Edge refinement -> Start
```
![Screenshot_20191029_103139](https://user-images.githubusercontent.com/31344317/67732247-0d537380-fa3e-11e9-914b-6c597176b4b7.png)

This process choose an edge with a large error and re-performs scan matching between the keyframes connected with the edge. We use the relative pose estimated by pose graph optimization as the initial guess. Since the estimated relative pose is expected to be close to the true pose, the scan matching with the good initial guess likely to converge to a good result. If the fitness score between the keyframes is improved after the re-scan matching process, the relative pose constraint is updated with the new pose.

![Screenshot_20191029_103148 png](https://user-images.githubusercontent.com/31344317/67732525-fe20f580-fa3e-11e9-8cf4-741a0641e704.jpg)

## Plane Constraints <a name="plane"></a>

We still see global distortion on the map. First, create several plane constraints to make the floor plane flat: ``` Right click a point on the ground -> Plane detection ``` To extract plane candidate points, tweak the region growing parameters and click ```Perform```. Orange points are points to be used for the following plane detection process. Check if they are all lying on the plane. If not, tweak "Smoothness threshold" and re-press ```Perform```. Then, to perform RANSAC-based plane detection, click ```Detect```. The rainbow points represent the points detected as the inliers of the plane. If they are all on the plane to be detected, press ```Add edge``` to add a plane vertex to the pose graph.

![Screenshot_20191029_112904](https://user-images.githubusercontent.com/31344317/67732644-67086d80-fa3f-11e9-9a38-6a96a8c622bd.png)


![Screenshot_20191029_103237 png](https://user-images.githubusercontent.com/31344317/67732630-5bb54200-fa3f-11e9-9d17-9f5591644195.jpg)

To make the plane the reference ground plane (nx=0, ny=0, nz=1, d=0), ```Right click the plane -> Prior -> Ground (UnixZ, Zero)```. Then, the map is optimized and aligned to the XY-plane. 

![Screenshot_20191029_103248](https://user-images.githubusercontent.com/31344317/67733182-ecd8e880-fa40-11e9-9e1d-f063c2c26ecf.png)

Add a few more plane vertices to make the ground completely flat.

![Screenshot_20191029_103426 png](https://user-images.githubusercontent.com/31344317/67733988-37f3fb00-fa43-11e9-9b10-775bfd1eec9c.jpg)

To make the corridor straight, add two new wall planes at the both sides of the corridor. Then, ```Right click a plane -> Loop begin -> Right click another one -> Loop end". Configure parameters as follows and press "Add Edge":

- Plane mode: PRALLEL
- Information scale: 1000.0

![Screenshot_20191029_103530 png](https://user-images.githubusercontent.com/31344317/67734318-17787080-fa44-11e9-9784-48bf59b77ede.jpg)

Now, the corridor looks straight. You can add more wall planes to further improve the map quality.

![Screenshot_20191029_103816 png](https://user-images.githubusercontent.com/31344317/67734321-18110700-fa44-11e9-9381-e9fd804745a6.jpg)
![Screenshot_20191029_103824 png](https://user-images.githubusercontent.com/31344317/67734322-18110700-fa44-11e9-9e56-0a1eaccd3859.jpg)

## Multiple Map Merging <a name="merge"></a>

```
Menubar -> File -> Open -> Merge map
```

![Screenshot_20191029_103937 png](https://user-images.githubusercontent.com/31344317/67734383-47c00f00-fa44-11e9-88b0-30065b9497bb.jpg)

Add an edge between frames in each of the maps (All the vertices must be in a single graph for optimization). 

![Screenshot_20191029_103959 png](https://user-images.githubusercontent.com/31344317/67734385-4858a580-fa44-11e9-86e3-04ab22cb1f96.jpg)
![Screenshot_20191029_104028 png](https://user-images.githubusercontent.com/31344317/67734386-4858a580-fa44-11e9-9aef-a214b1e2b1ce.jpg)

The very first vertex of the second map has been fixed, and it prevents the map to be fused into the other map. Unfix that vertex and perform graph optimization.

```
Menubar -> Graph editor -> Unfix Vertex 343
Menubar -> Graph -> Optimize
```

Perform automatic loop closing to fuse the two maps into one.

```
Menubar -> Graph -> Automatic loop detection -> OK
```

![Screenshot_20191029_104125 png](https://user-images.githubusercontent.com/31344317/67734387-4858a580-fa44-11e9-8b07-7e3eca6aad52.jpg)
![Screenshot_20191029_104211 png](https://user-images.githubusercontent.com/31344317/67734388-4858a580-fa44-11e9-8080-2e3d0a7b758e.jpg)

(under constraction)