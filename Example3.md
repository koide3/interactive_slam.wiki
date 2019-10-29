In this example, we correct a distorted map with loop closing, edge refinement, and plane constraints, then merge it with another map.

Example graph files: 
  - [centrair_100_corrected.tar.gz](https://drive.google.com/open?id=1LmJyeloFGUKmLettE4uPt5wbCHP3mTSK) (18MB)
  - [centrair_101_graph.tar.gz](https://drive.google.com/open?id=1KfI_OayJgnyqE5ANGavdRZu3rPGRCqC-) (200MB)


### Loading Map Data

Open "centrair_101_graph":

```
Menubar -> File -> Open -> New map -> Choose "centrair_101_graph"
```

You see a largely distorted map generated from odometry data given by LeGO-LOAM (Disable z_clipping in the Shader setting window to see the entire map). Let's correct this using several map correction features.
![Screenshot_20191029_101343 png](https://user-images.githubusercontent.com/31344317/67730818-8c927880-fa39-11e9-98af-215418654941.jpg)

### Manual Loop Closing

Choose two keyframes to make a loop constraint.

```
Right click a keyframe -> Loop begin -> Right click another one -> Loop end
```
![Screenshot_20191029_102002 png](https://user-images.githubusercontent.com/31344317/67731040-307c2400-fa3a-11e9-81f2-032ef2089631.jpg)

You'll see a sub-window to estimate the relative pose between the selected keyframes. First, make an initial guess using FPFH-based pose estimation:
``` Auto align -> OK ```
This global registration method may fail sometimes. If it fails, align the keyframes roughly using "PX, PY, PZ, RX, RY, RZ" pose controllers. Once the keyframes are roughly aligned, perform scan matching for fine registration: ```Scan matching -> OK``` Check if the alignment is fine, and then click ```Add edge``` to add a relative pose edge to the pose graph.

Note: see PCL documentation([FPFH](http://pointclouds.org/documentation/tutorials/alignment_prerejective.php), [Registration](http://docs.pointclouds.org/1.8.1/group__registration.html)) for the details of the parameters.

![Screenshot_20191029_102048 png](https://user-images.githubusercontent.com/31344317/67731083-5b667800-fa3a-11e9-8c2a-d3696931b204.jpg)
