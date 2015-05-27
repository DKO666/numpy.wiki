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

    # Similar to the version in the function above, but both argument checking
    # and conversion are folded into a single function.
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

    # Identical to the version in the function above
    def _numpy_ufunc_reduce(self, a, out=None, **kwargs):
        if not self._can_handle(a):
            return NotImplemented
        else:
            a = np.asarray(a)
        if out is not None:
            if not self._can_handle_ufunc(out):
                return NotImplemented
            else:
                out = np.asarray(out)
        return ufunc.reduce(a, out=out, **kwargs)
```

# opt-out.1

```
class MyNdarray(object):
    __numpy_binop_override__ = True

    _known_classes = (np.ndarray,)

    def _can_handle_binop(self, other):
        if isinstance(other, self._known_classes + (MyNdarray,)):
            return True
        if getattr(other, "__numpy_binop_override__", False):
            return False
        return True

    def __add__(self, other):
        if not _can_handle_binop(other):
            return NotImplemented
        return self._numpy_ufunc_call_unchecked(np.add, self, other)

    def __radd__(self, other):
        if not _can_handle_binop(other):
            return NotImplemented
        return self._numpy_ufunc_call_unchecked(self.add, other, self)

    def __iadd__(self, other):
        if not _can_handle_binop(other):
            raise TypeError("sorry, standard Python provides no way for "
                            "the RHS object to perform an in-place operation")
        return self._numpy_ufunc_call_unchecked(self.add, self, other,
                                                out=self)

    def __sub__(self, other):
        if not _can_handle_binop(other):
            return NotImplemented
        return self._numpy_ufunc_call_unchecked(np.subtract, self, other)

    def __rsub__(self, other):
        if not _can_handle_binop(other):
            return NotImplemented
        return self._numpy_ufunc_call_unchecked(np.subtract, other, self)

    def __isub__(self, other):
        if not _can_handle_binop(other):
            raise TypeError("sorry, standard Python provides no way for "
                            "the RHS object to perform an in-place operation")
        return self._numpy_ufunc_call_unchecked(np.subtract, self, other,
                                                out=self)

    # ... repeat for every binop ...

    def _can_handle_ufunc(self, other):
        if isinstance(other, self._known_classes + (MyNdarray,)):
            return True
        if hasattr(other, "__numpy_ufunc__"):
            return False
        return True

    def __numpy_ufunc__(self, ufunc, method, args, kwargs):
        if method == "__call__":
            return self._numpy_ufunc_call(ufunc, args, **kwargs)
        elif method == "reduce":
            return self._numpy_ufunc_reduce(ufunc, *args, **kwargs)
        else:
            raise NotImplementedError("it's just an example ok")

    def _numpy_ufunc_call(self, ufunc, *args, out=None, **kwargs):
        # This is only called for explicit ufunc calls, not for binops. It
        # performs the ufunc-specific argument checking, and then the actual
        # implementation of the call is in _numpy_ufunc_call_unchecked.
        for arg in args:
            if not self._can_handle_ufunc(arg):
                return NotImplemented
        if out is not None:
            if not isinstance(out, tuple):
                out = (out,)
            for arg in out:
                if not self._can_handle_ufunc(arg):
                    return NotImplemented
        return self._numpy_ufunc_call_unchecked(ufunc, *args, out=out, **kwargs)

    def _numpy_ufunc_call_unchecked(self, ufunc, *args, out=None, **kwargs):
        # This is the logic shared by both direct ufunc calls and
        # binops. Since these need different checking, they are each
        # responsible for ensuring that the arguments are ones we can handle;
        # this method itself takes this for granted and should never return
        # NotImplemented.
        new_args = []
        for arg in args:
            new_args.append(np.asarray(arg))
        args = new_args
        if out is not None:
            if not isinstance(out, tuple):
                out = (out,)
            new_out = []
            for arg in out:
                new_out.append(np.asarray(arg))
            out = tuple(new_out)
        return ufunc(*args, out=out, **kwargs)

    def _numpy_ufunc_reduce(self, ufunc, a, out=None, **kwargs):
        if not self._can_handle_ufunc(a):
            return NotImplemented
        else:
            a = np.asarray(a)
        if out is not None:
            if not self._can_handle_ufunc(out):
                return NotImplemented
            else:
                out = np.asarray(out)
        return ufunc.reduce(a, out=out, **kwargs)
```