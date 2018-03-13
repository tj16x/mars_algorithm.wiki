## **Multi-scale Anisotropic Rough Surface** (MARS) Algorithm 

Thomas O. Jelly / 2018.

***

**Description of MARS algorithm**

The MARS algorithm generates irregular heightmaps by correlating the elements of Gaussian random matrices using a moving average (MA) process. The MARS algorithm is largely based upon the method of Patir (1978) and has been extended here to have periodic boundary conditions. 

The MARS algorithm can be summarised in 4 steps:

1. Specify an autocorrelation coefficient function (ACF) in order to control the average size and orientation of the surface  features.
2. Solve a set of simultaneous non-linear equations using a non-linear conjugate gradient (NCGM) method in order to obtain a set of MA coefficients.
3. Generate a Gaussian random number matrix.
4. Take weighted linear combinations of the Gaussian random matrix using the MA coefficients in order to produce a heightmap.

Additional details of the surface generation algorithm are provided by Patir (1978). A detailed overview of non-linear conjugate gradient methods is provided by Shewchuk (1994).

***

**How to install MARS**

First, clone the repo by issuing the command
```
foo@bar:~$ git clone https://github.com/tj16x/mars_algorithm
```
and then change directory 
```
foo@bar:~$ cd mars_algorithm
```
The contents of this directory are as follows
```
foo@bar:~$ ls
heightmap.dat main.py       mars
```
where *heightmap.dat* is an example heightmap file, *main.py* is a python script which can be used to create new heightmaps and  *mars* is a directory that contains the MARS algorithm source code.

***

**Module dependencies for MARS**

Before using the MARS algorithm, you must first ensure that the python modules "numpy" and "scipy" are installed on your local machine. 

If the numpy module is already installed on your local machine, then you will be able to reproduce the following code
```
foo@bar:~$ python -c "import numpy"
foo@bar:~$ echo $?
0                                # numpy exists in system
```
A similar test can applied to check if the scipy module is available for use. 

If either of the modules are unavailable, then you will encounter an error. For example, if the scipy module is unavailable, then you will be able to reproduce the following code
```
foo@bar:~$ python -c "import scipy"
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ImportError: No module named scipy
foo@bar:~$ echo $?
1                                # scipy module does not exist in system
```

If you need to install additional python modules, then one option is to use the "pip" package manager. First, install pip by issuing the command
```
foo@bar:~$ sudo apt-get install python-pip 
```
Next, install the numpy and scipy modules by issuing the command 
```
foo@bar:~$ sudo pip install numpy scipy
```
If the installation is successful, then both modules will be available for use.

***

**Minimal Working Example**

To run MARS, issue the following command 
```
foo@bar:~$ python main.py
```


Open the heightmap.dat file using your favourite text editor (e.g. vi) by issuing the command
```
foo@bar:~$ vi heightmap.dat
```
and you should see
```
128
128
1.000000000000
1.000000000000
0       0        0.220521391210
1       0       -0.047684731551
2       0        0.501365167224
3       0       -0.049224044147
4       0        0.834137286520
.       .              .
.       .              . 
.       .              .
```

***

**Some example surfaces**

***

If you encounter an error, please email thomas.jelly@glasgow.ac.uk for support.

***

**References**

[Patir, N., 1978. A numerical procedure for random generation of rough surfaces. Wear, 47(2), pp.263-277](https://www.sciencedirect.com/science/article/pii/0043164878901576).

[Shewchuk, J. R., 1994. An Introduction to the Conjugate Gradient Method Without the Agonizing Pain. School of Computer Science. Carnegie Mellon University](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf).

***

**Acknowledgments**

This work was carried out at the [University of Glasgow](https://www.gla.ac.uk/colleges/scienceengineering/) and was funded by the [Engineering and Physical Sciences Research Council (EPSRC) Grant EP/P004687/1](http://gow.epsrc.ac.uk/NGBOViewGrant.aspx?GrantRef=EP/P004687/1). T.O.J. extends personal thanks to Dr. A. Busse, Dr. S. Sarakinos, Mr. O. Zhdanov and Dr. E. R. Smith for their help and support.

***
