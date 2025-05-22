# Module `decorator`

```python
import pratik.decorator
```

This module provides utility decorators to simplify and standardize function behavior across the library.  
It currently includes the deprecated decorator, which marks functions as deprecated and issues a DeprecationWarning when
they are used.  

The decorators defined in this module are useful for improving code maintainability, signaling lifecycle changes (like
deprecation), and enabling additional behavior transparently.  
As the library evolves, more decorators may be added.

# Function @deprecated

```python
from pratik.decorator import deprecated

@deprecated
class DeprecatedClass:
    pass

@deprecated("Use OtherClass() instead.")
class OtherDeprecatedClass:
    pass

@deprecated
def deprecated_function():
    pass

@deprecated("Use other_function() instead.")
def other_deprecated_function():
    pass

var1 = DeprecatedClass()
var2 = OtherDeprecatedClass()
deprecated_function()
other_deprecated_function()
```

```
<input>:1: DeprecationWarning: DeprecatedClass() is deprecated and will be removed in a future version.
<input>:1: DeprecationWarning: OtherDeprecatedClass() is deprecated: Use OtherClass() instead.
<input>:1: DeprecationWarning: random_function() is deprecated and will be removed in a future version.
<input>:1: DeprecationWarning: other_deprecated_function() is deprecated: Use other_function() instead.
```

Use this decorator to mark functions as deprecated. It raises a DeprecationWarning at runtime and optionally explains
what to use instead. You can use it with or without arguments.