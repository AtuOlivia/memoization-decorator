# Memoization Decorator

A Python project implementing a memoization decorator for function performance optimization.

## Overview

This project demonstrates:
- Implementation of a memoization decorator in Python
- Performance comparison between memoized and non-memoized functions
- Understanding Python closures and decorators
- Application to computationally expensive functions

## Features

- Generic memoization decorator that works with functions of 1-2 arguments
- Automatic result caching based on input arguments
- Performance benchmarking utilities
- Examples with log-gamma and other mathematical functions

## Usage

```python
from memoize import memoize
import time

@memoize
def expensive_function(x):
    # Some expensive computation
    result = compute_something(x)
    return result

# First call computes the result
result1 = expensive_function(10)  # Takes time

# Second call with same argument uses cached result
result2 = expensive_function(10)  # Instant!
```

## Implementation Details

The decorator uses a dictionary to cache results based on function arguments. It automatically handles:
- Functions with one argument
- Functions with two arguments
- Cache invalidation and management

## Performance Benefits

Memoization significantly improves performance for:
- Recursive functions with overlapping subproblems
- Functions called repeatedly with the same arguments
- Computationally expensive mathematical operations

## Files

- `ps4.qmd` - Complete analysis and implementation details
- `test_plot.png` - Performance comparison visualization

## Author

AtuOlivia

## License

This project was created for STAT243 Statistical Computing course.

