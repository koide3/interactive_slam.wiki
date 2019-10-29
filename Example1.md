In this example, we correct a map (pose graph) constructed by [hdl_graph_slam](https://github.com/koide3/hdl_graph_slam). 

Example bag file: [hdl_400_dumped.tar.gz](https://drive.google.com/open?id=1NqJwdkazMABVqryBUvV0CRXRuw9diMr8)  (The example file can be reproduced with [hdl_graph_slam](https://github.com/koide3/hdl_graph_slam#example2-outdoor))

1. Start ***interactive_slam***
```bash
rosrun interactive_slam interactive_slam
```
![Screenshot_20191016_170941 png](https://user-images.githubusercontent.com/31344317/66903019-a8ab1880-f03c-11e9-8c14-69c1e94633d9.jpg)

2. Open graph directory

```
Menubar -> File -> Open -> New map -> Choose hdl_400_dumped directory
```

![Screenshot_20191016_171424 png](https://user-images.githubusercontent.com/31344317/66903021-a8ab1880-f03c-11e9-8121-f5d0619f7ef5.jpg)

3. Perform automatic loop closing

```
Menubar -> Graph -> Automatic loop detection
```

Configure the loop detection parameters as follows and press "Start" button:

Scan matching
- Method: NDT_OMP
- Fitness score thresh: 0.5

Loop detection
- Distance thresh: 20
- Accum distance thresh: 25 or 0.5 (dense loop closing)

![Screenshot_20191016_171914](https://user-images.githubusercontent.com/31344317/66901246-4bfa2e80-f039-11e9-946d-5386b3c30652.png)

Before loop closing:
![Screenshot_20191016_172412 png](https://user-images.githubusercontent.com/31344317/66903027-a943af00-f03c-11e9-974b-1c7991312933.jpg)

After loop closing (Accum distance thresh = 25):  
(Doubled walls are corrected)
![Screenshot_20191016_171930 png](https://user-images.githubusercontent.com/31344317/66903023-a8ab1880-f03c-11e9-9645-89b8c7d13fba.jpg)

After dense loop closing (Accum distance thresh = 0.5):
![Screenshot_20191016_172153 png](https://user-images.githubusercontent.com/31344317/66903025-a943af00-f03c-11e9-8193-e2b08d058ea4.jpg)

4. Save corrected graph

```
Menubar -> File -> Save -> Save map data -> Choose the destination directory
```

5. Export point cloud

```
Menubar -> File -> Save -> Export point cloud -> Choose the destination filename
```
You can open the exported point cloud with any PCD compliant viewers (e.g., pcl_viewer and CloudCompare)

![Screenshot_20191016_175231 png](https://user-images.githubusercontent.com/31344317/66903663-d775be80-f03d-11e9-92ca-76916b56b080.jpg)