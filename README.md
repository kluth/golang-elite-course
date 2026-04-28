# Level 4: Slices & Memory

### 📝 Recap
The Echo-Blade must be cloned! Slices share the same backing array unless copied.

### ⌨️ Syntax Help
`copy(dst, src)` copies elements. `make([]T, len, cap)` allocates a slice.

### 📚 Best Resources
- [Go Blog: Slices Internals](https://blog.golang.org/slices-intro)
- [Go by Example: Slices](https://gobyexample.com/slices)

## Instructions
1. Implement `CloneAndModify` using `copy()`.
2. `go test -v .`