# Welcome to the FractalErosion wiki!

With this little project I would like to create the rendering of a realistic-looking landscape.

* Creation of a fractal base landscape (random midpoint displacement). This is completed.
* Erosion of the landscape to gain more realism. I have tried a simpler droplet erosion and a more complex hydraulic model. Finally quite satisfied with an adapted droplet erosion model: faster and somewhat realistic-looking
* Rendering of the landscape via direction-of-descend strokes (Buchin et al.) - more or less done

## Droplet Erosion

Raindrops hit the soil, a small portion is excavated and starts sliding downhill, depositing a bit along the way till the soil/water-droplet is completely deposited or hits a depression.

The drop hits the ground and digs out a bit of soil:
![](https://github.com/Unilmalas/FractalErosion/blob/master/drop%20notes%200.jpg)

The droplet then slides down the steepest gradient and deposits material along the way:
![](https://github.com/Unilmalas/FractalErosion/blob/master/drop%20notes%201.jpg)

## Iterative Erosion

Droplet erosion turns out to be quite slow, in addition I am not really impressed by the results (and it did require a lot of parameter tweaking). This iterative model is much rougher, yet surprisingly realistic and very fast. The algorithm is quite simple:

* split terrain into 2x2-patches (i.e. 1/2 the length of the entire terrain for the first iteration)
* find highest and lowest patch (I used the average of the four corners, added the midpoint later - does not seem to have a big effect)
* erode highest and deposit to lowest patch
* split the 2x2 again into smaller 2x2-patches (going from 4 total to 16) and erode/deposit on each 2x2 of the smaller grid
* I increase the eroded/deposited mass with each iteration. I found this creates interesting smaller-scale features.
* Rinse and repeat

This is very fast and develops nice erosion features. I did expect some artefacts at the the limits but the increased erosion at smaller squares seems to entirely remove this.

## Direction-of-Descend Strokes

(from K. Buchin et al.)

Short overview of the entire stroke drawing process:
![](https://github.com/Unilmalas/FractalErosion/blob/master/strokes%20notes%200.jpg)

Starting from terrain data (DEM) the first step is a local approximation: gradient g = (p, q) on height field h(x, y): (p, q) = (dh/dx, dh/dy).

The very first version of strokes:
![](https://github.com/Unilmalas/FractalErosion/blob/master/1st%20stroke%20tst.png)

Path tracing:
* determine seed points at hierarchy h
* stroke path along the steepest slope: x'=grad(h(x(t))
* store path in reference image I
* check for collisions at image I (leading to possible stroke end)

use 2nd order Bezier to render higher-order-strokes into image storage - will need to do this while working through the stroke hierarchy to detect collisions of lower- and higher-hierarchy-strokes (see bezier01.html and terrstroke01.html for some tests) - this is now working.

Light: higher-hierarchy strokes traced first. For layer i with threshold ti: i<j: ti>=tj N . L < ti (N...normal, L...light direction); lamda n = ( light_max - light_min) / (n+1) ti = light_max - lamda i

For now just light and dark:
![](https://github.com/Unilmalas/FractalErosion/blob/master/stokes%20Nov16.png)

With improvements on strokes for a more artistic rendering:
![](https://github.com/Unilmalas/FractalErosion/blob/master/FE%20Mar26.png)


Stroke rendering: extrusion of point P: P0 = P +- 1/2 N (V . W), then path perturbation - next step, based on M.  P.  Salisbury,  S.  E.  Anderson,  R.  Barzel,  and D. H. Salesin.  Interactive pen-and-ink illustration. In Proc. of SIGGRAPH ’94, pages 101–108, 1994. 

## Neural Net Erosion

I have trained a very simple neural network on 2 x 2 erosion patterns (see Python script). I deliberately trained the network on as minimal a pattern as possible (i.e. 2 x 2 instead of 3 x 3 or more). Applying the trained network to a terrain model yields very nice results despite the absolute minimal setup - and just with one pass, i.e. very fast.

The terrain pre NN erosion:
![](https://github.com/Unilmalas/FractalErosion/blob/master/terrain%20pre%20NN%20erosion.png)

The terrain post NN erosion (pending some cleanup handling of the outer edges):
![](https://github.com/Unilmalas/FractalErosion/blob/master/terrain%20post%20NN%20erosion.png)

