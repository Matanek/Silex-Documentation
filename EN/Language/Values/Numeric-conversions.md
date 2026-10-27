# Convert a number

The `as` operator converts a numeric value to the requested type. The
conversion is checked: Silex stops it if the target type cannot represent the
value without loss.

## Request an explicit conversion

This program converts the same integer to `uint8` and `float64`:

```sx
func main() {
    let count = 42
    let byte = count as uint8
    let precise = count as float64

    print(byte)
    print(precise)
}
```

It prints:

```text
42
42.0
```

The target type follows `as`. The compiler therefore infers `uint8` for `byte`
and `float64` for `precise`.

## Understand the check

An explicit conversion must preserve the exact value. For example,
`255 as uint8` succeeds, while `256 as uint8` fails because a `uint8` cannot
hold `256`. Likewise, a floating-point number can become an integer only when
it is in range and has no fractional part.

Some widening conversions are implicit, including `int8` to `int64`, `uint8`
to `uint64`, and `float32` to `float64`. Other family or width changes may
require `as`. You may also write it when an implicit conversion should remain
visible.

`as` converts numeric values only. It does not turn a number into text or
change the type of another value.

## Deliberately round floating precision

`round_float<T>(value)` converts a number to `float32` or `float64`,
explicitly allowing rounding. The target type is required; `float` means
`float32`. Fragment:

```sx
let precise:float64 = 0.1
let rounded = round_float<float32>(precise)

assert(rounded == 0.1)
assert((rounded as float64) != precise)
```

The result is the nearest representable number in the target format. A tie
between two representable values selects the one with an even final bit.
Conversion preserves signed zeros, produces subnormals or zero on underflow,
and produces
infinity when the rounded result exceeds the format's finite range. Infinities
and NaNs propagate; no particular NaN payload is guaranteed. Between floating
formats, a conversion to the same width or a widening conversion loses no
precision.

The argument may also be written as `value:precise`. The source may be an
integer or floating value; the target must be floating. This operation does
not round a number to an integer. `as` retains its lossless check; using
`round_float` makes acceptance of rounding explicit. This intrinsic function
is called directly rather than used as a function value.

[Back to values](README.md) · [Choose a built-in type](Built-in-types.md)
