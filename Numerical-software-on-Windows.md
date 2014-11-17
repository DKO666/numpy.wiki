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

## Background

### Common compiler collections on Windows

#### Microsoft Visual Studio

See [Visual Studio page on Wikipedia](http://en.wikipedia.org/wiki/Microsoft_Visual_Studio).
This is the platform compiler for Windows.  Express edition is free to
download. Compiles C and C++, but Microsoft does not make a Fortran compiler.

See [MSVC and
Python](http://matthew-brett.github.io/pydagogue/python_msvc.html) for a list
of MS Visual C versions and download links.

[Free x86 and AMD64 (x86-64) VC90 c-compilers for Python-2.7 are now available from Microsoft.](http://www.microsoft.com/en-us/download/details.aspx?id=44266)

#### Cygwin

[Cygwin](http://www.cygwin.com) is a Unix-like environment on Windows.  It
includes the full GNU compiler collection and the Unix build tools.  gcc
compilers link against a C runtime in a Cygwin-specific DLL providing a POSIX
compatibility layer.  This can cause problems when different libraries compile
against different versions of the DLL.  It is easy to run into problems with
[multiple copies of the
DLL](http://cygwin.com/faq.html#faq.using.multiple-copies)

#### MinGW

See [MinGW page on Wikipedia](http://en.wikipedia.org/wiki/Mingw).

MinGW is a port of of the GNU compiler collection to Windows that links
against the Microsoft C runtime libraries.  It is 32-bit only.

#### MinGW-w64

See [MingGW-w64 sourceforge page](http://mingw-w64.sourceforge.net) and
[section in MinGW wikipedia article](http://en.wikipedia.org/wiki/MinGW#MinGW-w64)

Another port of of the GNU compiler collection to Windows implementing
multilib (32- and 64- bit compilation from the same compiler).

Much younger than the MinGW project, and under rapid development.

#### Intel compilers

See [Intel C compilers](http://software.intel.com/en-us/c-compilers). Seem to
be somewhere upward of $1000 for Windows C compiler.

The [Intel developer license
agreement](http://software.intel.com/sites/default/files/managed/95/23/Intel_SW_Dev_Products__EULA.pdf)
says:

> D. DISTRIBUTION: Distribution of the Redistributables is also subject to the
> following limitations:

> [clauses i through iii omitted]

> (iv) shall use a license agreement that prohibits disassembly and reverse
> engineering of the Redistributables,

> (v) shall indemnify, hold harmless, and defend Intel and its suppliers from
> and against any claims or lawsuits, including attorney's fees, that arise or
> result from your distribution of any product.

"Redistributables" does appear to cover run-time DLLs, it wasn't immediately
clear to me (MB) whether it referred to statically linked object code.

See below for discussion of Intel Fortran compiler.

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
  license.  Even with the modified license, the open-source developer has to
  take responsibility for legal fees that they are unlikely to be able to pay.

  See discussions about [MKL on numpy mailing
  list](http://numpy-discussion.10968.n7.nabble.com/Windows-wheels-using-MKL-td37097.html)
  and [MKL on Julia issues](https://github.com/JuliaLang/julia/issues/4272).
* AMD Core Math Library -
  [ACML](http://developer.amd.com/tools-and-sdks/cpu-development/amd-core-math-library-acml).
  It is free of cost to use, and appears to perform roughly as well as the MKL
  in [some
  tests](http://eigen.tuxfamily.org/index.php?title=Benchmark-March2009), and
  moderately worse [in
  others](http://www.wittwer.nl/wp-content/uploads/2009/08/blas_lapack.pdf). It does not contain cblas interface.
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
* [GotoBLAS2](https://www.tacc.utexas.edu/tacc-projects/gotoblas2). A library
  written by Kazushige Goto, and released under a BSD license, but no longer
  maintained. Goto now works for Intel. At or near the top of benchmarks on
  which it has been tested (e.g [BLAS LAPACK
  review](http://www.wittwer.nl/wp-content/uploads/2009/08/blas_lapack.pdf),
  [Eigen benchmarks](http://eigen.tuxfamily.org/index.php?title=Benchmark)).
  Like MKL and ACML, GotoBLAS2 chooses routines at runtime according to the
  processor. Does not detect modern processors (after 2011).
* [OpenBLAS](http://www.openblas.net) Fork of GotoBLAS2 updated for newer
  processors.  [Actively merging pull
  requests](https://github.com/xianyi/OpenBLAS/pulls?direction=desc&page=1&sort=created&state=closed).
  Some recent worries about bugs and lack of tests on the [numpy mailing
  list](http://mail.scipy.org/pipermail/numpy-discussion/2014-March/069659.html)
  and the [octave
  list](http://article.gmane.org/gmane.comp.gnu.octave.maintainers/38746)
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
* [BLIS](https://code.google.com/p/blis): "BLIS is a software framework for
  instantiating high-performance BLAS-like dense linear algebra libraries".
  BSD license. It can be compiled into a BLAS library. As of writing (April
  2014) [Windows builds are
  experimental](https://code.google.com/p/blis/wiki/FAQ#Can_I_build_BLIS_on_Windows_/_Mac_OS_X?).
  BLIS [does not do run-time hardware
  detection](https://code.google.com/p/blis/wiki/FAQ#Does_BLIS_automatically_detect_my_hardware?).
* [COBLAS](https://github.com/rljames/coblas) - "Reference BLAS library in
  C99", BSD license. A quick look at the code in April 2014 suggested it used
  very straightforward implementations that are not highly optimized.

## Fortran

The options for a 64-bit Fortran compiler on Windows are:

* [Cygwin gfortran](http://cygwin.com/cygwin/packages/x86_64/gcc-fortran)
* MinGW-w64 gfortran
* [Intel Fortran](http://software.intel.com/en-us/fortran-compilers).  "From
  $849".  This Intel document on
  [redistribution](http://software.intel.com/sites/default/files/m/d/4/1/d/8/11x_Redistribution_FAQ_Windows.pdf)
  appears to say that binaries built with Intel Fortran have no extra license
  restrictions unless they link to any of: the IMSL numerical library; the MKL;
  the Intel Performance Primitives; or the Intel Threading Building Blocks.
  For any of these libraries, terms similar to the MKL license apply - users
  must agree not to reverse engineer the libraries, and you must agree to pay
  for Intel's lawyers if Intel gets sued.
* [Portland Group Visual Fortran](http://www.pgroup.com/products/pvf.htm).
  [Free license offer](https://www.pgroup.com/purchase/freepvf.php) for US and
  German academics until June 30th 2014. License for run-time files is
  [similar to MKL license](http://www.pgroup.com/doc/LICENSE.txt) making it
  very unattractive for open source development.  Standard cost appears to be
  $140 for a single seat Academic license.
* [Absoft](http://www.fortran.com/products-page) (from $289 academic, $697
  commercial).
* gfortran from [Fortran tools for
  Windows](http://www.fortran.com/products-page/compilers/fortrantools-for-windows)
* [NAG Fortran builder](http://www.nag.com/nagware/NP/fortranbuilder.asp)
* [Lahey Fortran](http://www.lahey.com/lf75/lf75.htm) - from $175 for
  an educational license for Lahey / GNU Fortran.
* [Simply Fortran](http://packages.simplyfortran.com) - GNU Fortran with an
  IDE and package manager.  It is free to download, but will disable some of
  the features of the IDE [after 30 days](http://simplyfortran.com/download)
  unless you register. Registration costs $99.

If all Fortran code is compatible with Fortran 77, it is also possible to
compile the Fortran code with a C compiler by converting the Fortran code to C
with [f2c](http://en.wikipedia.org/wiki/F2c).

## Mixing Cygwin / MinGW and Visual Studio

Various problems can arise - see [OpenBLAS with
VS](https://github.com/xianyi/OpenBLAS/wiki/How-to-use-OpenBLAS-in-Microsoft-Visual-Studio) and [MSVC and MinGW DLLs](http://www.mingw.org/wiki/MSVC_and_MinGW_DLLs) for examples.

Applications and DLLs have to make sure that they do not use different MSVC
runtime libraries in the same process.

MinGW-w64 lacks intrinsic support for choosing MSVC run-times as a gcc option.
For example, Python 3.3 was compiled with MSVC 10 (VS 2010). A Python
extension will be in the same process as Python, and so will also need to link
against the MSVC 10 run-times.

The workaround is to create and patch the gcc specs file for the particular
MSVC runtime you want to link against.

## Unix-like build systems

* [Cygwin](http://www.cygwin.com) contains a full range of Unix build tools.
* [msys](http://www.mingw.org/wiki/MSYS) is "a collection of GNU utilities
  such as bash, make, gawk and grep to allow building of applications and
  programs which depend on traditionally UNIX tools to be present. It is
  intended to supplement MinGW and the deficiencies of the cmd shell."  MSYS
  can also be used with MinGW-w64. It contains make and autoconf and a minimal
  bash shell.
* [msys2](http://sourceforge.net/projects/msys2) is "an updated, modern
  version of MSYS, both of which are Cygwin (POSIX compatibility layer) forks
  with the aim of better interoperability with native Windows software."  It
  can install MinGW-w64 from its own package manager.

Another option is using cross-compilers like [MXE](http://mxe.cc).  MXE does
MinGW builds from Linux.

## An aside - finding DLLs

If a program tries to load a DLL called ``mylibrary.dll``, Windows has to
decide which directories it should search for ``mylibrary.dll``.

Applications and libraries often need to ship DLLs, and they need to make sure
the application / libraries finds the correct version.

One place that Windows looks for DLLs is on the system $PATH (the ``%PATH%``
variable in ``cmd.exe``, or ``$env:PATH`` in Powershell).  It is not safe in
general to put our own ``mylibrary.dll`` into some system directory like
``WINDOWS/system`` because another application may depend on a different
version of the DLL that is also called ``mylibrary.dll``.

For reference here is the [standard DLL search
algorithm](http://msdn.microsoft.com/en-us/library/ms682586.aspx#standard_search_order_for_desktop_applications).
See this [exploration of DLL search
settings](http://www.flounder.com/loadlibrary_explorer.htm) for more
explanation.

Alternative strategies for finding the right DLL are:

* Putting the required DLL in the same directory as the calling executable,
  assuming the standard search order is in place.
* Using the ``LOAD_WITH_ALTERED_SEARCH_PATH`` flag to the DLL loading call
  ``LoadLibraryEx``.  In this case you get the [alternate DLL search
  algorithm](http://msdn.microsoft.com/en-us/library/windows/desktop/ms682586.aspx#alternate_search_order_for_desktop_applications),
  which looks in the directory containing the loading DLL instead of the
  directory containing the calling executable.
* Setting an extra DLL search directory with
  [SetDllDirectory](http://msdn.microsoft.com/en-us/library/windows/desktop/ms686203.aspx).
  The Microsoft documentation on the
  [LoadLibraryEx](http://msdn.microsoft.com/en-us/library/windows/desktop/ms684179.aspx>)
  call says this about ``SetDllDirectory``:

  > However, be aware that using SetDllDirectory effectively disables safe DLL
  > search mode while the specified directory is in the search path and it is
  > not thread safe.  If possible, it is best to use AddDllDirectory to modify a
  > default process search path.

  See the [standard DLL search
  algorithm](http://msdn.microsoft.com/en-us/library/ms682586.aspx#standard_search_order_for_desktop_applications)
  for more detail on safe DLL search mode.
* Adding a specific directory to the search path with
  [AddDllDirectory](http://msdn.microsoft.com/en-us/library/windows/desktop/hh310513.asp).
  This only works for updated Windows 7 and later.
* Using [private
  assemblies](http://msdn.microsoft.com/en-us/library/windows/desktop/ff951638.aspx)
  to specify a set of DLLs specific to the application.

## Building installers for numerical libraries on Windows

### Numpy / scipy

See [Building numpy / scipy](http://www.scipy.org/scipylib/building).

Standard Windows compile uses:

* MinGW or Cygwin for build tools
* ATLAS for BLAS / LAPACK
* MinGW or Cygwin for Fortran

Standard numpy and scipy binary releases on Windows use pre-compiled ATLAS
libraries and are 32-bit only because of the difficulty of compiling ATLAS on
64-bit Windows.  Because of the problem of locating DLLs, ATLAS is linked
statically.

### R

See [building R from
source](http://cran.r-project.org/doc/manuals/R-admin.html#Building-from-source)
and [R Windows
toolset](http://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset).

In the Windows toolset page, a typical quote:

> We have found that the build process for R is quite sensitive to the choice
> of tools: please follow our instructions exactly, even to the choice of
> particular versions of the tools

The R build depends on a customized set of [Windows tools for
R](http://cran.r-project.org/bin/windows/Rtools). These include [copies of
Cygwin command line
tools](http://cran.r-project.org/doc/manuals/R-admin.html#The-command-line-tools)
and a [copy of the MinGW-w64
toolchain](http://cran.r-project.org/doc/manuals/R-admin.html#The-MinGW_002dw64-toolchain)

So, R uses:

* MinGW / Cygwin copies for build tools
* [Copies of reference BLAS](http://cran.r-project.org/bin/windows/base/rw-FAQ.html#Can-I-use-a-fast-BLAS_003f)
* MinGW for Fortran

### Octave

See [Octave for Windows](http://wiki.octave.org/Octave_for_Microsoft_Windows)
and [Octave-forge Windows
directory](https://sourceforge.net/p/octave/code/HEAD/tree/trunk/octave-forge/admin/Windows/).

Octave [Windows binary releases on the main sourceforge
site](http://sourceforge.net/projects/octave/files/Octave%20Windows%20binaries/)
are behind compared with Mac (3.6.4 vs 3.8.0). The top of the Octave Windows
page says:

> GNU Octave is primarily developed on GNU/Linux and other POSIX conformal
> systems. The ports of GNU Octave to Windows use different approaches to get
> most of the original Octave and adapt it to Microsoft Windows idiosyncrasies
> (eg: dynamic libraries, file paths, permissions, environment variables, GUI
> system, etc). Bear this in mind and don't panic if you get unexpected
> results.

There is a [current Octave build for
windows](http://article.gmane.org/gmane.comp.gnu.octave.maintainers/38124)
using the [MXE cross compiler](http://mxe.cc).

Tools, BLAS and Fortran use are a little confusing across the range of Octave
builds:

* There appear to be Octave builds with MinGW, Cygwin and MSVC. The current
  MinGW builds look like they are 32-bit.  Approach seems to be to specify a
  custom MSYS / MinGW environment via
  [install.cmd](https://sourceforge.net/p/octave/code/HEAD/tree/trunk/octave-forge/admin/Windows/mingw-w64/dependencies/mingwinstaller/install.cmd)
  scripts to get dependencies.  MSVC builds apparently need MSYS - see [this
  email
  thread](http://octave.1599824.n4.nabble.com/Octave-Visual-Studio-build-td4650732.html).
* BLAS is both of (choice of) OpenBLAS and ATLAS
* MinGW builds use gfortran. It's not clear to me (MB) how the MSVC builds
  deal with Fortran. They may use MinGW gfortran - see links in [this
  thread](http://octave.1599824.n4.nabble.com/Octave-Visual-Studio-build-td4650732.html)

### Sage

See [installing sage from
source](http://www.sagemath.org/doc/installation/source.html)

Sage can only be built on Cygwin on Windows.  Uses:

* Cygwin for build chain
* [Blas from ATLAS](http://www.sagemath.org/doc/installation/source.html#system-specific-requirements)
* Fortran from gfortran

### Scilab

See [compiling scilab for
Windows](http://wiki.scilab.org/Compiling%20Scilab%205.x%20under%20Windows)

The instructions include this command to checkout requirements for Windows:

    svn export --force --username anonymous --password Scilab svn://svn.scilab.org/scilab/trunk/Dev-Tools/SE/Prerequirements/Windows scilab

This fetches a large number of Windows binary packages that appear to include
compiled reference BLAS, ATLAS, OpenBLAS, MKL, Python, java.

So:

* MSVC for build chain
* One of reference BLAS, ATLAS, OpenBLAS, MKL
* [Intel Fortran XE
  2011](http://wiki.scilab.org/Visual%20Studio%20C%2B%2B%202008%20Pro%20%26%20Intel%20Fortran%2011)
  or [f2c](http://wiki.scilab.org/Visual%20Studio%20C%2B%2B%202008%20Express)
  for Fortran sources.

### Julia

See [building juilia on Windows](https://github.com/JuliaLang/julia/blob/master/README.windows.md)

Julia uses [MinGW-builds](https://sourceforge.net/projects/mingwbuilds) -
binary builds of dual 32- / 64-bit MinGW compilers.

* MinGW-builds / MSYS2 or MinGW-builds / MSYS for Unix build tools
* OpenBLAS compiled as part of the build process
* Fortran by
  [gfortran](https://github.com/JuliaLang/julia/blob/master/README.md#Required-Build-Tools-External-Libraries)