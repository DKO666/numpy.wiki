Fast numerics need optimized libaries for BLAS and LAPACK.   They also often
need a Fortran compiler.

Windows does not have a standard BLAS or LAPACK library installed, and none of
the current options are attractive for open source projects.

Mingw is the only freely available Fortran compiler for Windows.  It is not
straightforward to use Mingw with other standard Windows compilers like Visual
Studio.

## Background

### Open-source numerical software

* [numpy and scipy](http://scipy.org) libraries for Python
* [R](http://www.r-project.org) language for statistical computing
* [GNU Octave](https://www.gnu.org/software/octave) numerical computing
  language
* [Sage](http://sagemath.org) mathematics software system
* [Scilab](http://www.scilab.org)
* [Julia](http://julialang.org)

All of these need a Fortran compiler and use BLAS / LAPACK libraries.

http://www.scipy.org/scipylib/building/
http://cran.r-project.org/doc/manuals/R-admin.html#Building-from-source
http://www.gnu.org/software/octave/doc/interpreter/Build-Tools.html#Build-Tools
http://www.sagemath.org/doc/installation/source.html
http://wiki.scilab.org/Compiling%20Scilab%205.x%20under%20Windows
https://github.com/JuliaLang/julia/blob/master/README.windows.md

### BLAS / LAPACK libraries

Libraries available on Windows are:

* Intel Math Kernel Library (MKL): http://software.intel.com/en-us/intel-mkl
* AMD Core Math Library (ACML) : http://developer.amd.com/tools-and-sdks/cpu-development/amd-core-math-library-acml/
* Netlib reference implementation
* gotoBLAS : https://www.tacc.utexas.edu/tacc-projects/gotoblas2/
* OpenBLAS (based on gotoBLAS) : http://www.openblas.net/
