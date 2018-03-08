### **Multi-scale Anisotropic Rough Surface** (MARS) Algorithm 

Thomas O. Jelly / 2018.

***

**How to install MARS**

Clone the repo via the command line
```
foo@bar:~$ git clone https://github.com/tj16x/mars_algorithm
```
and then change directory 
```
foo@bar:~$ cd mars_algorithm
```

***

**How to use MARS**

Use your favourite text editor (e.g. vi) to open the python script
```
foo@bar:~$ vi main.py
```

which will produce 

```
# Author:     Thomas Oliver Jelly.
# Location:   University of Glasgow.
# Purpose:    Multi-scale Anisotropic Rough Surface (MARS) algorithm.
# Contact:    thomas.jelly@glasgow.ac.uk

import mars
import numpy as np


"""
Input Variables:
n     : number of streamwise points in the correlation function
m     : number of spanwise   points in the correlation function
N     : number streamwise points on the height map
M     : number spanwise points on the height map
dx    : sampling interval in streamwise direction
dy    : sampling interval in spanwise direction
cutoff: cutoff for correlation function
fout  : heightmap filename
"""

n=8
m=n
N=128
M=N
dx=1
dy=1
cutoff=1e-5
fout='heightmap.dat'

# Create an instance of the surface class
s= mars.surface(n,m,M,N,cutoff,dx,dy)

# Step 1: Specify ACF
acf= s.acf()

# Step 2: Assemble & solve nonlinear system of equations
guess= s.f0()
alpha= s.ncgm(guess)

# Step 3: Generate a random number matrix
rand= s.eta()

# Step 4: Generate the heightmap
hmap= s.heightmap(alpha,rand)

# Step 5: Save the surface
s.save(fout)
```

***

**Minimal Working Example**

To run MARS, issue the following command 
```
foo@bar:~$ python main.py
```

If you encounter an error, please email thomas.jelly@glasgow.ac.uk for support.

***

**Computational aspects of MARS**

Under construction.

***

**References**

[Patir, N., 1978. A numerical procedure for random generation of rough surfaces. Wear, 47(2), pp.263-277](https://www.sciencedirect.com/science/article/pii/0043164878901576).

[Shewchuk, J. R., 1994. An Introduction to the Conjugate Gradient Method Without the Agonizing Pain. School of Computer Science. Carnegie Mellon University.](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf).

***

**Acknowledgments**

This work was carried out at the [University of Glasgow](https://www.gla.ac.uk/colleges/scienceengineering/) and was funded by the [Engineering and Physical Sciences Research Council (EPSRC) Grant EP/P004687/1](http://gow.epsrc.ac.uk/NGBOViewGrant.aspx?GrantRef=EP/P004687/1). T.O.J. extends personal thanks to Dr. A. Busse, Dr. S. Sarakinos and Mr. O. Zhdanov for their help and support.

***
