In this section, you'll add a single generic function that can receive a map containing either integer or float value, effectively replacing the two functions you just created with a single function.

To support value of either type, you'll write a function that declares **type parameters** in addition to its ordinary parameters. These type parameters make the function **generic**, enabling it to work with arguments of different types. Each type parameter has a **type parameter constraint**, specifying the permissible type.

For example:

```go
func SumIntsOrFloats[K comparable, V int64 | float64](m map[K]V) V {}
```

- `[K comparable, V int64 | float64]` - type parameter
- `K comparable` - type parameter constraint. `comparable` is a predeclared constraint in Go. It allows any type whose value may be used as an operand of the comparison operators `==` and `!=`. Go requires that the map's keys be comparable. So declaring K as `comparable` is necessary so you can use K as the key in the map variable. It also ensures that the calling code uses an allowable type for map keys
- `V int64 | float64` - type parameter constraint, or just "type constraint"
- `(m map[K]V)` - ordinary parameter

The calling code, on the other hand, will need a way to specify whether it's calling with an integer or float. This is where type argument comes in to help. For example:

```go
si := SumIntsOrFloats[string, int64](ints)
sf := SumIntsOrFloats[string, float64](ints)
```