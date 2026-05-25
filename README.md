# Elite Go Systems Architect Course

[![Go](https://img.shields.io/badge/Go-1.24-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![TDD](https://img.shields.io/badge/TDD-Mandatory-blueviolet)](https://github.com/kluth/golang-elite-course)

> **Master Go (Golang) systems programming — from concurrency and networking to distributed systems and performance optimization.**  
> Part of the [Elite Programming Course Series](https://github.com/kluth/golang-elite-course).

## 🌍 Available Languages

| Language | Repository |
|----------|-----------|
| 🇬🇧 English | [golang-elite-course](https://github.com/kluth/golang-elite-course) |
| 🇩🇪 Deutsch | [golang-elite-course-de](https://github.com/kluth/golang-elite-course-de) |
| 🇮🇹 Italiano | [golang-elite-course-it](https://github.com/kluth/golang-elite-course-it) |
| 🇳🇱 Nederlands | [golang-elite-course-nl](https://github.com/kluth/golang-elite-course-nl) |
| 🇹🇷 Türkçe | [golang-elite-course-tr](https://github.com/kluth/golang-elite-course-tr) |
| 🇸🇪 Svenska | [golang-elite-course-sv](https://github.com/kluth/golang-elite-course-sv) |

## 📚 Course Modules

| Module | Topic | Description |
|--------|-------|-------------|
| 01 | **Go Fundamentals** | Types, structs, interfaces, error handling |
| 02 | **Concurrency** | Goroutines, channels, select, sync primitives |
| 03 | **Networking** | TCP/HTTP servers, gRPC, WebSockets |
| 04 | **Testing** | Unit tests, benchmarks, fuzzing, TDD workflow |
| 05 | **Performance** | Profiling, escape analysis, optimization techniques |
| 06 | **Distributed Systems** | Raft consensus, distributed caching, service mesh |
| 07 | **Systems Programming** | OS internals, cgo, unsafe, assembly |
| 08 | **Production** | Deployment, observability, CI/CD, monitoring |

## 🚀 Getting Started

```bash
# Clone
git clone https://github.com/kluth/golang-elite-course.git
cd golang-elite-course

# Each module has its own directory with exercises
cd 01-fundamentals

# Run tests (TDD — all exercises have pre-written tests)
go test ./...

# Or work through exercises
go run main.go
```

## 🧪 TDD Workflow

This course follows **eTDD (Enforced Test-Driven Development)**:

1. 📝 Read the exercise description
2. ❌ Run tests — they fail (red)
3. 💻 Write your solution
4. ✅ Run tests — they pass (green)
5. 🔄 Refactor if needed
6. 📤 Commit and move to next exercise

## 📄 License

MIT — Free for personal and educational use.
