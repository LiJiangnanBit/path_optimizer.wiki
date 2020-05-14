## 1. Reference path generation.

### (1) Reference path search.

![lattice-search-smooth.png](https://i.loli.net/2020/05/12/kfT3H5G9ALMOUl6.png)

The graph search method is used to find a collision-free reference path around the reference points. In the image above, the red points are the reference points input to the program. The orange curve is the approximation of these points using B-spline. A set of points are sampled uniformly along the orange curve and shifted laterally to get the light blue points. Then we use Dijkstra's algorithm on these points to find a new reference path (the green curve). The cost function consists of two terms: the deviation from the global path, and the minimum distance to the obstacles.

### (2) Reference path smoothing

The green curve is smoothed to get the yellow curve. There are several smoothing implementations in the program, but I haven't decided which is the best one  So I'll just skip this part for now.

## 2. Path optimization.
(1) Use four circles to represent the vehicle.

(2) Sample uniformly along the smoothed reference path to get n points, with a spacing of 0.3m. Each point will correspond to a vehicle state to form a path. 

(3) For each point, assuming that the vehicle center (rear axle) coincides with that point, calculate the lower and upper bounds of the circles. These bounds will be used as constraints of the optimization later.

(4) Formulate QP.
The vehicle state <a href="https://www.codecogs.com/eqnedit.php?latex=[x,&space;y,&space;\phi,&space;k]^T" target="_blank"><img src="https://latex.codecogs.com/gif.latex?[x,&space;y,&space;\phi,&space;k]^T" title="[x, y, \phi, k]^T" /></a> in the Frenet frame is <a href="https://www.codecogs.com/eqnedit.php?latex=[e_{y},&space;e_{\phi},&space;k]^T" target="_blank"><img src="https://latex.codecogs.com/gif.latex?[e_{y},&space;e_{\phi},&space;k]^T" title="[e_{y}, e_{\phi}, k]^T" /></a>. After the optimization, n vehicle states in the Frenet frame, corresponding to the n points on the reference path, are calculated to form a path.  
**State variables**: z = <a href="https://www.codecogs.com/eqnedit.php?latex=[e_{y1},&space;e_{\phi1},&space;k_1,&space;e_{y2},&space;e_{\phi2},&space;k_2...e_{yn},&space;e_{\phin},&space;k_n]^T" target="_blank"><img src="https://latex.codecogs.com/gif.latex?[e_{y1},&space;e_{\phi1},&space;k_1,&space;e_{y2},&space;e_{\phi2},&space;k_2...e_{yn},&space;e_{\phin},&space;k_n]^T" title="[e_{y1}, e_{\phi1}, k_1, e_{y2}, e_{\phi2}, k_2...e_{yn}, e_{\phin}, k_n]^T" /></a>  
**Control variables**: u = <a href="https://www.codecogs.com/eqnedit.php?latex=[k^\prime_1,k^\prime_2,...k^\prime_n]^T" target="_blank"><img src="https://latex.codecogs.com/gif.latex?[k^\prime_1,k^\prime_2,...k^\prime_n]^T" title="[k^\prime_1,k^\prime_2,...k^\prime_n]^T" /></a> (curvature's derivative w.r.t. the arc length s).  
According to [Trajectory planning under vehicle dimension constraints using sequential linear programming](https://arxiv.org/abs/1704.06325) III-A, the linearized and discretized system dynamics are <a href="https://www.codecogs.com/eqnedit.php?latex=z_{i&plus;1}=A_iz_i&plus;B_iu_i&plus;g_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?z_{i&plus;1}=A_iz_i&plus;B_iu_i&plus;g_i" title="z_{i+1}=A_iz_i+B_iu_i+g_i" /></a>.  


