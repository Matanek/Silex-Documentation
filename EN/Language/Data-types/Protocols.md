# Define a contract with a protocol

A protocol declares the methods that a conforming type exposes. A method
without a body must be provided by the type; a method with a body supplies
default behavior.

```sx
protocol Drawable {
    func draw()
}

struct Sprite:Drawable {
    func draw() {
        print("sprite")
    }
}

func main() {
    var drawable:Drawable = Sprite()
    drawable.draw()
}
```

Conformance is nominal: the type must name the protocol. A method with the
right form is not sufficient by itself.

## Require a property

A protocol may require reading, or both reading and writing, without imposing
storage:

```sx
protocol Named {
    name:str { get }
}

protocol Renamable {
    name:str { get set }
}
```

A compatible `let` or `var` field satisfies `{ get }`. A `var` field or `var`
property satisfies `{ get set }`; its setter may be implicit or explicit.
`let` and `var` are not allowed in the protocol itself. See the [complete
property contract](Properties.md).

## Store a conforming value

```sx
var drawable:Drawable = Sprite()
drawable.draw()
```

A protocol value exposes only the protocol requirements. A structure is copied
into this dynamic value; a class preserves its shared identity. Calls through
a protocol value are treated as mutable, so a direct receiver is declared with
`var`.

A module may declare a helper accepting a protocol without defining a concrete
conformance itself. Its body remains type checked even when the program does
not call it. An actual call still requires a nominally conforming value; an
abstract declaration does not create a default implementation.

Named arguments in a call through a protocol use the protocol's labels, even
when the concrete implementation names its parameters differently.

## Provide default behavior

Add a method body to let conformers reuse its implementation:

```sx
protocol Session {
    func title() str { return "Session" }
}

struct Legacy:Session {}

struct Editor:Session {
    func title() str { return "Editor" }
}

func main() {
    var legacy = Legacy()
    var editor:Session = Editor()
    print(legacy.title())
    print(editor.title())
}
```

The program prints `Session`, then `Editor`. An explicit implementation replaces
the default. Concrete values, constrained generic functions, and protocol values
select the same implementation. A derived class can replace an inherited default
method using `override`.
The default method retains the visibility of its protocol declaration.

The body belongs to the protocol: `self` exposes its requirements, and call labels
come from those declarations. Members specific to a conforming type do not become
available there. The body retains its provider module's access rights; callers
do not acquire those rights. It is checked even without a conformer or a call.

A method returning an optional with `return null` can add an optional capability
without changing every existing conformer. A type providing that capability
returns a present value. Structure mutations are still written back into the
receiver; classes preserve their shared identity.

If several protocols provide default bodies for the same signature, the type
must supply an explicit implementation. Conformance order does not select a
default. A conformance added by an extension reuses defaults in the files that
activate that extension. Conformance is resolved in its declaring scope; an
extension activated only by a caller does not change that choice.

## Constrain a specialization

```sx
func render<T:Drawable>(value:T) {
    value.draw()
}

render(Sprite())
```

The compiler specializes the function for the concrete type. At this call
site, the protocol therefore creates no erased container. A type parameter
accepts at most one protocol constraint.

A class may name one base class first, then protocols. A structure names only
protocols. A derived class inherits its base's valid conformances.

## Declaration limits

Protocols are not generic and do not inherit from other protocols. Their methods
declare neither type parameters nor parameter defaults. Properties remain access
requirements without bodies. A method with a default body returns an owned value
or `void`, rather than an `@T` or `&T` borrow.

[Back to data types](README.md) ·
[Add a conformance with an extension](Extensions.md)
