# Level 7: Functional Options

### 📝 Recap
The Rune Forge! Use the Functional Options pattern for clean, extensible APIs.

### ⌨️ Syntax Help
`type Option func(*Server)`. Pass functions to a constructor to modify its state.

### 📚 Best Resources
- [Dave Cheney: Functional options for friendly APIs](https://dave.cheney.net/2014/10/17/functional-options-for-friendly-apis)
- [Golang Design Patterns: Options](https://refactoring.guru/design-patterns/builder/go/example)

## Instructions
1. Implement `WithPort(int) Option`.
2. `go test -v .`