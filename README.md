# Level 6: Interfaces

### 📝 Recap
The Monolithic Hydra! Use interfaces to define behavior implicitly.

### ⌨️ Syntax Help
`type Name interface { Method() }`. Any struct with `Method()` satisfies it.

### 📚 Best Resources
- [Effective Go: Interfaces](https://golang.org/doc/effective_go#interfaces)
- [Learn Go with Tests: Mocking](https://quii.gitbook.io/learn-go-with-tests/go-fundamentals/mocking)

## Instructions
1. Implement `Notifier` interface for `EmailSender`.
2. `go test -v .`