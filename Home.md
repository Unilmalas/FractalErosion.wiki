# Welcome to the FractalErosion wiki!

With this little project I would like to create the rendering of a realistic-looking landscape.

* Creation of a fractal base landscape (random midpoint displacement). This is completed.
* Erosion of the landscape to gain more realism. I have implemented an erosion model but I am still not entirely satisfied with the results.
* Rendering of the landscape via direction-of-descend strokes (Buchin et al.) - draft coding started, much has to be done here yet...

## Direction-of-Descend Strokes

(from K. Buchin et al.)

Starting from terrain data (DEM) the first step is a local approximation: gradient g = (p, q) on height field h(x, y): (p, q) = (dh/dx, dh/dy).
`    //  0
     // 3 1
     //  2
     // calculate gradient at xs, ys and find direction of steepest inc/dec
     // simultaneously check for max/min and ridges
     dh[3] = this.get(xs - half / 2, ys) - currheight;
     dh[1] = this.get(xs + half / 2, ys) - currheight;
     dh[0] = this.get(xs, ys + half / 2) - currheight;
     dh[2] = this.get(xs, ys - half / 2) - currheight;
     for(i=0; i<4; i++) {
         if(Math.abs(dh[i]) > lastmax) {
           lastmax = dh[i];
           lasti = i;
         }
         if(Math.abs(dh[i]) < lastmin) {
         lastmin = dh[i];
       }
     }
`

Path tracing:
1. deterrmine seed points at hierarchy h
2. stroke path along the steepest slope: x'=grad(h(x(t))
3. store path in reference image I
4. check for collisions at image I (leading to possible stroke end)

Light

Stroke rendering