# Level 2: Table-Driven Tests

### 📝 Recap
The Glitch Golem approaches! You must handle overflow and use table-driven tests for multiple scenarios.

### ⌨️ Syntax Help
Use a slice of structs for tables: `tests := []struct{ a, b int; want int }{ {1, 2, 3} }`.

### 📚 Best Resources
- [Go Wiki: TableDrivenTests](https://github.com/golang/go/wiki/TableDrivenTests)
- [Learn Go with Tests: Integers](https://quii.gitbook.io/learn-go-with-tests/go-fundamentals/integers)

## Instructions
1. Open `assignment.go`.
2. Implement `SafeAdd(a, b int32) (int32, error)`.
3. `go test -v .`