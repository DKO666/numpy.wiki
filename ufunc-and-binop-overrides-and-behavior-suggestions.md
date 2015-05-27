# Synopsis

This page lists several suggestions on how `__numpy_ufunc__`, `__array_priority__`, `ndarray` subclassing, and Python binary operations should work together in the future.

The discussion is ongoing in gh-5844. As sometimes code speaks more than words, and it is clumsy to revise an evolving suggestion in Github discussion thread, the latest suggestions can be kept here.

Let us assign a name and a revision number for each suggestion. Increment revision number on each edit.

# ufunc.1

```
class MyNdarray(np.ArrayLike):
    # ArrayLike is an abstract base class that just contains a bunch of
    # definitions like:
    #
    # def __add__(self, other):
    #     return np.add(self, other)
    # def __radd__(self, other):
    #     return np.add(other, self)
    # def __iadd__(self, other):
    #     return np.add(self, other, out=self)

    _known_classes = (np.ndarray,)

    def _can_handle(self, other):
        if isinstance(other, _known_classes + (MyNdarray,)):
            return True
        if hasattr(other, "__numpy_ufunc__"):
            return False
        return True

    def __numpy_ufunc__(self, ufunc, method, args, kwargs):
        if method == "__call__":
            return self._numpy_ufunc_call(ufunc, *args, **kwargs)
        elif method == "reduce":
            return self._numpy_ufunc_reduce(ufunc, *args, **kwargs)
        else:
            raise NotImplementedError("it's just an example ok")

    def _numpy_ufunc_call(self, ufunc, *args, out=None, **kwargs):
        new_args = []
        for arg in args:
            if not self._can_handle(arg):
                return NotImplemented
            new_args.append(np.asarray(arg))
        args = new_args
        if out is not None:
            if not isinstance(out, tuple):
                out = (out,)
            new_out = []
            for arg in out:
                if not self._can_handle(arg):
                    return NotImplemented
                new_out.append(np.asarray(arg))
            out = tuple(new_out)
        return ufunc(*args, out=out, **kwargs)

    def _numpy_ufunc_reduce(self, a, out=None, **kwargs):
        if not self._can_handle(a):
            return NotImplemented
        else:
            a = np.asarray(a)
        if out is not None:
            if not self._can_handle(out):
                return NotImplemented
            else:
                out = np.asarray(out)
        return ufunc.reduce(a, out=out, **kwargs)
```

# opt-out.3

```
class MyNdarray(object):
    __numpy_binop_override__ = True

    _known_classes = (np.ndarray,)

    def _can_handle(self, other):
        if isinstance(other, self._known_classes + (MyNdarray,)):
            return True
        if getattr(other, "__numpy_binop_override__", False):
            return False
        # potential addition/alternative: consider presence of
        # __numpy_ufunc__ as an opt-out
        return True

    def __add__(self, other):
        return self.__numpy_ufunc__(self.add, "__call__", (self, other), {})

    def __radd__(self, other):
        return self.__numpy_ufunc__(self.add, "__call__", (other, self), {})

    def __iadd__(self, other):
        # IF we want to never give `other` the opportunity to do an out-of-place
        # operation:
        return np.add(self, other, out=self)
        # OTHERWISE:
        return self.__numpy_ufunc__(self.add, "__call__", (self, other), out=self)

    # ... repeat for every binop ...

    # Implementation of __numpy_ufunc__ is the same as in ufunc.1 above

    def __numpy_ufunc__(self, ufunc, method, args, kwargs):
        if method == "__call__":
            return self._numpy_ufunc_call(ufunc, *args, **kwargs)
        elif method == "reduce":
            return self._numpy_ufunc_reduce(ufunc, *args, **kwargs)
        else:
            raise NotImplementedError("it's just an example ok")

    def _numpy_ufunc_call(self, ufunc, *args, out=None, **kwargs):
        new_args = []
        for arg in args:
            if not self._can_handle(arg):
                return NotImplemented
            new_args.append(np.asarray(arg))
        args = new_args
        if out is not None:
            if not isinstance(out, tuple):
                out = (out,)
            new_out = []
            for arg in out:
                if not self._can_handle(arg):
                    return NotImplemented
                new_out.append(np.asarray(arg))
            out = tuple(new_out)
        return ufunc(*args, out=out, **kwargs)

    def _numpy_ufunc_reduce(self, a, out=None, **kwargs):
        if not self._can_handle(a):
            return NotImplemented
        else:
            a = np.asarray(a)
        if out is not None:
            if not self._can_handle(out):
                return NotImplemented
            else:
                out = np.asarray(out)
        return ufunc.reduce(a, out=out, **kwargs)
```