# Level 3: Encapsulation

### 📝 Recap
The Sentinel guards the vault! Learn how Go uses capitalization to control visibility.

### ⌨️ Syntax Help
Lowercase fields like `secretID` are private to the package. Uppercase like `Name` are public.

### 📚 Best Resources
- [Effective Go: Names](https://golang.org/doc/effective_go#names)
- [Go by Example: Structs](https://gobyexample.com/structs)

## Instructions
1. Implement `NewUser` constructor returning `*User`.
2. Implement `ID() string`.
3. `go test -v .`