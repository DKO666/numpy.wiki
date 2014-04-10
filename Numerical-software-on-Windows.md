## Introduction

This is a survey of the build dependencies of numerical software on Windows.

Fast numerics need optimized libraries for
[BLAS](http://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms) and
[LAPACK](http://en.wikipedia.org/wiki/LAPACK).   They also need a Fortran
compiler to make use of standard Fortran numerical libraries.

Most numerical programming development happens in Unix, and most open-source
software is cross-platform.  Building many numerical libraries needs a
Unix-like build system such as `make` and `autoconf`.

## Open-source numerical software

A selected list:

* [numpy and scipy](http://scipy.org) numerical libraries for Python
* [R](http://www.r-project.org) language for statistical computing
* [GNU Octave](https://www.gnu.org/software/octave) numerical computing
  language
* [Sage](http://sagemath.org) mathematics software system
* [Scilab](http://www.scilab.org) software for numerical computation
* [Julia](http://julialang.org) dynamic programming language for technical
  computing

All of these need to compile Fortran code and use BLAS / LAPACK libraries -
see below.

## BLAS / LAPACK libraries

This is a list of Windows libraries offering BLAS and / or LAPACK with the
[CBLAS](http://www.prism.gatech.edu/~ndantam3/cblas-doc/doc/html/main.html) C
language wrappers:

* Intel Math Kernel Library -
  [MKL](http://software.intel.com/en-us/intel-mkl). Good performance on
  [benchmarks](http://www.wittwer.nl/wp-content/uploads/2009/08/blas_lapack.pdf)
  across the range, [except on AMD
  processors](http://www.agner.org/optimize/blog/read.php?i=49#49). Costs
  "from $499" per machine in simultaneous use.  Linkable files can be
  redistributed with open-source applications, but with these restrictions
  from the [MKL
  license](http://software.intel.com/en-us/sites/default/files/Intel_SW_Dev_Products_EULA-may2012.pdf):

  > D. DISTRIBUTION: Distribution of the Redistributables is also subject to
  > the following limitations:

  > [clauses i through iii omitted]

  > (iv) shall use a license agreement that prohibits disassembly and reverse
  > engineering of the Redistributables,

  > (v) shall indemnify, hold harmless, and defend Intel and its suppliers
  > from and against any claims or lawsuits, including attorney's fees, that
  > arise or result from your distribution of any product.

  In practice this makes it impossible to release a binary compilation of an
  MKL linked project under an unmodified open-source license. Open source
  projects often want to allow automated installation without needing
  explicit agreement to license terms, and this would not conform to the MKL
  license terms.  Even with the modified license, the open-source developer
  has to take responsibility for legal fees that they are unlikely to be able
  to pay.
* AMD Core Math Library -
  [ACML](http://developer.amd.com/tools-and-sdks/cpu-development/amd-core-math-library-acml).
  It is free of cost to use, and appears to perform roughly as well as the MKL
  in [some
  tests](http://eigen.tuxfamily.org/index.php?title=Benchmark-March2009), and
  moderately worse [in
  others](http://www.wittwer.nl/wp-content/uploads/2009/08/blas_lapack.pdf).
  Binaries linked against ACML have to conform to the [ACML
  license](http://amd-dev.wpengine.netdna-cdn.com/wordpress/media/2013/12/ACML_June_24_2010_v2.pdf),
  which, as for the MKL, requires software linked to the ACML to subject users
  to the ACML license terms including:

  >  2. Restrictions. The Software contains copyrighted and patented
  >  material, trade secrets and other proprietary material. In order to
  >  protect them, and except as permitted by applicable legislation, you
  >  may not:

  >  a) decompile, reverse engineer, disassemble or otherwise reduce the
  >  Software to a human-perceivable form;

  >  b) modify, network, rent, lend, loan, distribute or create derivative
  >  works based upon the Software in whole or in part [...]

* Netlib reference implementation - [netlib BLAS](http://www.netlib.org/blas),
  [netlib LAPACK](http://www.netlib.org/lapack/index.html).  Most available
  benchmarks (e.g [R
  benchmarks](http://cran.r-project.org/web/packages/gcbd/vignettes/gcbd.pdf),
  [BLAS LAPACK
  review](http://www.wittwer.nl/wp-content/uploads/2009/08/blas_lapack.pdf))
  show the reference BLAS / LAPACK to be considerably slower than any
  optimized library.
* [gotoBLAS](https://www.tacc.utexas.edu/tacc-projects/gotoblas2http://www.lahey.com/lf75/lf75.htm). A library
  written by Kazushige Goto, and released under a BSD license, but no longer maintained. Goto now works for Intel. At or near the top of benchmarks on which it has been tested
  (e.g [BLAS LAPACK
  review](http://www.wittwer.nl/wp-content/uploads/2009/08/blas_lapack.pdf),
  [Eigen benchmarks](http://eigen.tuxfamily.org/index.php?title=Benchmark)).
  Like MKL and ACML, gotoBLAS chooses routines at runtime according to the processor. Does
  not detect modern processors (after 2011).
* [OpenBLAS](http://www.openblas.net) Fork of gotoBLAS updated for newer
  processors.  Appears to have only [three active
  developers](https://github.com/xianyi/OpenBLAS/blob/develop/CONTRIBUTORS.md).
  Some worries about [bugs and lack of
  tests](http://mail.scipy.org/pipermail/numpy-discussion/2014-March/069659.html).
* Automatically tuned linear algebra software
  [ATLAS](http://math-atlas.sourceforge.net/). BSD license.  Uses
  comprehensive tests of parameters on a particular machine to chose from a
  range of algorithms to optimize BLAS and some LAPACK routines.  Modern
  versions (>= 3.9) perform reasonably well on
  [benchmarks](http://cran.r-project.org/web/packages/gcbd/vignettes/gcbd.pdf).
  Each ATLAS build is optimized for a particular machine (processor
  capabilities, L1 / L2 cache size, memory speed), and ATLAS does not select
  routines at runtime but at build time, meaning that a default ATLAS build
  can be badly optimized for a particular processor.  ATLAS is difficult to
  build on Windows, and is [not well optimized for Windows 64
  bit](http://math-atlas.sourceforge.net/atlas_install/node57.html).

## Fortran

The options for a 64-bit Fortran compiler on Windows are:

* Cygwin gfortran
* MinGW64 gfortran
* [Intel Fortran](http://software.intel.com/en-us/fortran-compilers).  "From
  $849".  This Intel document on
  [redistribution](http://software.intel.com/sites/default/files/m/d/4/1/d/8/11x_Redistribution_FAQ_Windows.pdf)
  appears to say that binaries built with Intel Fortran have no extra license
  restrictions unless they link to any of: the IMSL numerical library; the MKL;
  the Intel Performance Primitives; or the Intel Threading Building Blocks.
  For any of these libraries, terms similar to the MKL license apply - users
  must agree not to reverse engineer the libraries, and you must agree to pay
  for Intel's lawyers if Intel gets sued.
* [Absoft](http://www.fortran.com/products-page) (from $289 academic, $697
  commercial).
* gfortran from [Fortran tools for
  Windows](http://www.fortran.com/products-page/compilers/fortrantools-for-windows)
* [NAG Fortran builder](http://www.nag.com/nagware/NP/fortranbuilder.asp)
* [Lahey Fortran](http://www.lahey.com/lf75/lf75.htm) - from $175 educational
  license for Lahey / GNU Fortran.

?? Comment about integrating MinGW with Visual Studio builds?

## Unix-like build systems

* [Cygwin](http://www.cygwin.com) contains a full range of Unix build tools.
  However, by default, builds on Cygwin link to a Cygwin-specific DLL
  providing as posix compatibility layer.  This can cause problems when
  different libraries compile against different versions of the DLL.  It is
  easy to run into problems with [multiple copies of the DLL](http://cygwin.com/faq.html#faq.using.multiple-copies)
* [msys](http://www.mingw.org/wiki/MSYS) provides a build toolchain including
  the [MinGW](http://www.mingw.org/) set of GNU compiler tools.  MinGW tries
  to link against Microsoft C run-time libraries.  MSYS and MinGW are 32-bit
  only.
* [msys2](http://www.mingw.org/wiki/MSYS2) is the current development version
  of MSYS, and supports 64-bit compilation using the
  [MinGW64](http://mingw-w64.sourceforge.net/) 32 and 64-bit GNU compilers.
  However, it is experimental and changes rapidly.

## Building installers for numerical libraries on Windows

Build instructions on Windows for:

* [numpy / scipy](http://www.scipy.org/scipylib/building)
* [R](http://cran.r-project.org/doc/manuals/R-admin.html#Building-from-source)
* [octave](http://www.gnu.org/software/octave/doc/interpreter/Build-Tools.html#Build-Tools)
* [sage](http://www.sagemath.org/doc/installation/source.html)
* [scilab](http://wiki.scilab.org/Compiling%20Scilab%205.x%20under%20Windows)
* [juilia](https://github.com/JuliaLang/julia/blob/master/README.windows.md)

## DLL versioning

?? Comments here about problem of putting DLLs on path?

?? Comments about different Microsoft C and C++ runtime libraries?
