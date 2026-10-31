# Provide a callback or call a C address

A system API can call a Silex function or supply its own function table.

## Expose a capture-free function

`C.function_address(callback)` returns an entry address that follows the target's
C ABI. The function must be resolved at compile time and capture no environment;
an immutable local alias preserves this capability. A static method reference
such as `Handlers.on_event` can also be inferred without a type annotation.
An instance-bound method carries its receiver and cannot supply this
capture-free C entry. A value received at runtime
or a mutable alias does not provide that contract. Explicitly specialize a
generic function with `C.function_address<T...>(callback)`.

The signature accepts C scalars, interop pointers, and the flat record parameters
described below. The result remains a C scalar, a pointer, or `void`. A
capture-free anonymous callback is also accepted when the compiler can resolve
its function.

`C.object_address(value)` and `C.object_from_address<T>(address)` transport a
class identity through a system callback's opaque context. Keep that object
alive until the system has finished using the context.

These operations belong to private adapters. They do not turn addresses into
public language values.

The C address identifies an adapter distinct from the ordinary Silex function
value. It translates registers, stack arguments, and floating-point results,
while preserving the native ABI's nonvolatile registers. Keeping an ordinary
function value and exposing its C entry therefore does not change how it is
called from Silex.

## Call a table entry

```sx
let method = C.load<uint>(vtable, 24 as uint)
let result = C.call<func(uint, int32) int32>(method, object, value)
```

`C.call<func(...) T>` applies the target's C ABI to a `uint` function address.
The signature is checked at compile time. Integer and floating-point scalars,
`C.Pointer<T>`, `C.MutablePointer<T>`, and `void` results follow the same rules
as `C.function`.

Parameters of `C.call` and callbacks may also be nonempty flat structures or
tuples whose fields all have type `int`, `uint`, or `float64`. These values are
passed by value in declaration order, with eight-byte fields aligned to eight
bytes. The adapter must verify that this layout exactly matches the C API's
type. The compiler selects native register, stack, or indirect-copy passing
according to the target.

Classes, protocols, inheritance, resources, collections, and nested records are
outside this surface. Record results and record parameters of `C.function` are
not accepted. The experimental LLVM backend currently rejects record callbacks
and indirect C calls; use the native backend for them.

Resolving the table, keeping its owner alive, and validating the address remain
the adapter's responsibility.

[Back to interop](README.md) · [Read the limits](Limits.md)
