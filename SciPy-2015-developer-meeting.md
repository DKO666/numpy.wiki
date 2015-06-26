Logistics: the main meeting will be **July 7** (the second day of tutorials, the day before the conference proper starts) at the ATT Center (same place as the conference), where we have a room reserved for 15-20 people with a whiteboard and TV with audiovisual hookups. (Many thanks to Jill Cowan and the SciPy organizers for arranging this!)

We'll also be doing a [preparatory call](http://mail.scipy.org/pipermail/numpy-discussion/2015-June/073111.html) sometime this week -- please fill out [the doodle](http://doodle.com/6b4s6thqt9xt4vnh) if you're interested.

If you are reading this and interested in any of the topics below, then you're invited!

Notes towards agenda (please add to this!):

* Project / organizational stuff:
  * We should formalize our relationship NumFOCUS (requires paperwork etc.)
  * Should we be formalizing our governance more generally? (E.g. procedures for decision making, assigning commit bits, etc.)
  * Release process -- is it doing what we want? Can we do better?
  * Getting more developers / maintainers
    * "If we had money, what would we spend it on?"
    * Jaime suggests GSoC as a potential source
  * Why is our mailing list and archive down every second week and what can we do about it?!

* The BLAS problem: which BLAS should we be shipping on OS X and Windows? Do we dare use OpenBLAS yet?

* Managing change:
  * Clarifying our policy on API compatibility -- official guidelines on what/how to deprecate, especially with regard to the C-API. How do we balance the trade-off between progress and compatibility.
  * ABI compatibility plans (cf. #5888)
    * Is there any way to get out of the 100%-locked-in ABI we currently have without causing unacceptable collateral damage? (<opinion Nathaniel> Example of something to aspire to: Python itself breaks ABI on every release but it's no big deal. <reply Ralf> this is a big deal with large costs, hence https://www.python.org/dev/peps/pep-0384/)

* Code-related questions:
  * Possible 2-5 year roadmaps:
    * Continue on as we have been?
    * Focus on putting down the shades and locking up to make way for another project?
    * numpy2?
    * Alternatives?
      * Nathaniel will sketch out a possible roadmap about decoupling arrays (data container) / dtypes (data type) / ufuncs (data operations), with the general goal of making it possible to swap in new container types, write new dtypes, and have ufuncs more flexibly work with both, with the general goal of letting `import numpy` remain the main API entry point even as new types of array libraries come into prominence?
  * using Cython in the NumPy core?
  * Making `np.random` implementation evolveable (Ralf: decided on, can we remove this item?)
  * Possibilities for making vectorized indexing less confusing (e.g. the idea of an `.oindex` attribute)
  * Future of the Matrix class. Have an official position on the future of the Matrix class.
  * Ditto for masked Arrays. (Chuck says: _Masked arrays are an important part of the scipy stack and we should modernize them and make them more maintainable. I like the idea that masked arrays should be a container class, which probably means that either the current inheritance from ndarray needs to be hidden, or possibly a new implementation needs to be done. This also ties into the numpy_ufunc discussion._)
  * Do we have any plan on what to do with the overlap between `numpy.linalg` and `scipy.linalg`? (NB: [libflame](http://www.cs.utexas.edu/~flame/web/libFLAME.html) provides a complete LAPACK implementation with no C, and we can probably track down the [main author](http://www.cs.utexas.edu/~field/) at the conference if we want.)
  * Same question for the overlap between `numpy.fft` and `scipy.fftpack`.
  * Can/should we make numpy less aggressive about creating object arrays? (#5303, #5353)
  * Adding benchmarks (using `asv` probably, similar to `scipy/benchmarks`).


# Downstream feedback

@shoyer (pandas, [xray](https://github.com/xray/xray)) sez: "unfortunately I will miss the meeting, but my wishlist can be summarized in two word: better dtypes! and better hooks for array-like classes. but really, what pandas needs is extensible dtypes"

@jreback (pandas) will be around in the afternoon