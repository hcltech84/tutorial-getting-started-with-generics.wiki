In this last section, you'll move the type constraint you defined earlier: 

`[K comparable, V int64 | float64]`

into its own **interface**:

```go
type Number interface {
  int64 | float64
}
```

so that you can reuse it in multiple places.