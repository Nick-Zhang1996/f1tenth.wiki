A path is a curve in 2D or 3D space for a robot to follow. Path optimization is the process of altering a path so that it maximizes a desired property. For the purpose of autonomous racing, that property is the minimal time to traverse the path. However, this direct formulation is challenging, and we instead minimize the cumulative curvature norm of the path, subject to the track boundary constraint. 

The code you'll be working with is in a submodule of the main repo, under `f1tenth/src/dcsl_f1tenth/dcsl_f1tenth/VipPathOptimization`
The repo itself is hosted at `https://github.gatech.edu/AE-VIP/VipPathOptimization/`, though you don't need to clone this separately. 

The `README.md` contains instructions to use the program. 