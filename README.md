# Level 10: Concurrency

### 📝 Recap
The Chronos Breach! Master goroutines and channels to build a Worker Pool.

### ⌨️ Syntax Help
`go func()` starts a goroutine. `ch <- val` sends to a channel, `<-ch` receives.

### 📚 Best Resources
- [Go by Example: Worker Pools](https://gobyexample.com/worker-pools)
- [Learn Go with Tests: Concurrency](https://quii.gitbook.io/learn-go-with-tests/go-fundamentals/concurrency)

## Instructions
1. Implement `WorkerPool`.
2. `go test -v .`