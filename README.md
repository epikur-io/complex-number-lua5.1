# Complex Numbers Library for Lua

A comprehensive pure Lua library for working with complex numbers, providing arithmetic operations, mathematical functions, and seamless integration with Lua's standard math library.


## Features

- Full complex number support: Create and manipulate complex numbers
- rithmetic operations: Addition, subtraction, multiplication, division, and exponentiation
- athematical functions: Trigonometric, hyperbolic, logarithmic, and root functions
- eamless integration: Overloads standard Lua math functions to handle complex numbers
- perator overloading: Use standard operators (`+`, `-`, `*`, `/`, `^`) with complex numbers
- Copatibility: Works with Lua 5.1+ (includes compatibility layer for Lua 5.2+ features)

## Installation
Simply include the complex.lua file in your project:

```lua
local complex = require("complex")
```

## Basic Usage

### Creating Complex Numbers

```lua
-- Using the constructor
local z1 = setmetatable({r=3, i=4}, complex)  -- 3 + 4i
local z2 = setmetatable({r=1, i=-2}, complex) -- 1 - 2i

-- Using arithmetic with the imaginary unit
local z3 = 5 + 2 * math.i  -- 5 + 2i
```

### Basic Operations

```lua
-- Arithmetic operations
local sum = z1 + z2        -- Addition
local diff = z1 - z2       -- Subtraction
local prod = z1 * z2       -- Multiplication
local quot = z1 / z2       -- Division
local power = z1 ^ z2      -- Exponentiation

-- Properties
local real_part = z1:real()     -- Get real part
local imag_part = z1:imag()     -- Get imaginary part
local magnitude = complex.abs(z1) -- Magnitude
local conjugate = complex.conj(z1) -- Complex conjugate
```

### Mathematical Functions

#### Elementary Functions

```lua
-- Exponential and logarithmic
local exp_z = complex.exp(z)    -- Exponential
local log_z = complex.log(z)    -- Natural logarithm
local sqrt_z = complex.sqrt(z)  -- Square root

-- Trigonometric
local sin_z = complex.sin(z)    -- Sine
local cos_z = complex.cos(z)    -- Cosine
local tan_z = complex.tan(z)    -- Tangent

-- Inverse trigonometric
local asin_z = complex.asin(z)  -- Arcsine
local acos_z = complex.acos(z)  -- Arccosine
local atan_z = complex.atan(z)  -- Arctangent
```

#### Hyperbolic Functions

```lua
-- Hyperbolic
local sinh_z = complex.sinh(z)  -- Hyperbolic sine
local cosh_z = complex.cosh(z)  -- Hyperbolic cosine
local tanh_z = complex.tanh(z)  -- Hyperbolic tangent

-- Inverse hyperbolic
local asinh_z = complex.asinh(z) -- Inverse hyperbolic sine
local acosh_z = complex.acosh(z) -- Inverse hyperbolic cosine
local atanh_z = complex.atanh(z) -- Inverse hyperbolic tangent
```

#### Special Functions


```lua
-- Argument (angle in polar coordinates)
local angle = complex.arg(z)

-- Roots of complex numbers
local roots = complex.roots(z, n)  -- Returns n-th roots of z
```

### Integration with Standard Math Library

```lua
-- These work with both real and complex numbers
math.sin(1.5)        -- Real number
math.sin(z1)         -- Complex number
math.sqrt(-1)        -- Returns complex number i
math.log(-5)         -- Returns complex logarithm
```

### Type Checking and Utilities

```lua
-- Type checking
complex.is.complex(z)   -- Check if value is a complex number
type(z)                 -- Returns "complex" for complex numbers

-- Copying
local z_copy = complex.copy(z1)
```

## Examples

```lua
-- Solve x² + 4x + 13 = 0
local a, b, c = 1, 4, 13
local discriminant = b^2 - 4*a*c
local root1 = (-b + math.sqrt(discriminant)) / (2*a)
local root2 = (-b - math.sqrt(discriminant)) / (2*a)

print(root1)  -- -2 + 3i
print(root2)  -- -2 - 3i
```

### Euler's Formula

```lua
local theta = math.pi / 4
local euler = complex.exp(setmetatable({r=0, i=theta}, complex))
-- Should equal cos(θ) + i·sin(θ)
```

## API Reference

### Core Functions

- `complex.abs(z)` - Absolute value (magnitude)
- `complex.conj(z)` - Complex conjugate
- `complex.copy(z)` - Create a copy
- `complex.arg(z)` - Argument (angle)
- `complex.roots(z, n)` - n-th roots of z

### Arithmetic Operators

- `z1 + z2` - Addition
- `z1 - z2` - Subtraction
- `z1 * z2` - Multiplication
- `z1 / z2` - Division
- `z1 ^ z2` - Exponentiation
- `-z` - Negation

### Accessors

- `z:real()` or `z:real(value)` - Get/set real part
- `z:imag()` or `z:imag(value)` - Get/set imaginary part

## Requirements

- Lua 5.1 or later
- Standard math library

## Credit

Credit goes to [http://philippe.castagliola.free.fr/LUA/complex.html](http://philippe.castagliola.free.fr/LUA/complex.html).

If your looking for a version optimized for Lua 5.2 have  a look at [https://github.com/aryajur/lua-complex/](https://github.com/aryajur/lua-complex/).
