---
name: go-cli
description: "Build Go CLI tools following Jacob2161's minimal style: stdlib flag, library-first design, Unix philosophy, structured args, optional slog, table-driven tests."
metadata:
  {
    "openclaw":
      {
        "emoji": "🔧",
        "requires": { "bins": ["go"] },
        "install":
          [
            {
              "id": "brew",
              "kind": "brew",
              "formula": "go",
              "bins": ["go"],
              "label": "Install Go (brew)",
            },
          ],
      },
  }
---

# Go CLI Skill

Build single-purpose Go CLI tools the right way: minimal, testable, scriptable. No frameworks. This follows Jacob2161's radically minimal style.

## Core Principles

1. **stdlib `flag`** — No cobra, no viper. Single-command tools don't need them.
2. **Library-first** — Business logic in an importable package. CLI is a thin wrapper.
3. **Unix philosophy** — Silent on success, stderr for errors, meaningful exit codes.
4. **Minimal dependencies** — One domain-specific dep max. stdlib for everything else.
5. **Structured args** — `FooArgs{}` struct, not 8 function parameters.
6. **Optional `*slog.Logger`** — Nil = silent. Non-nil = verbose. No globals.
7. **Context everywhere** — All I/O functions accept `context.Context`.
8. **Table-driven tests** — Always.

## Project Structure

Flat. No `cmd/`, no `internal/`, no `pkg/`. One sub-package for the library, `main.go` at root.

```
mytool/
├── main.go              # CLI entry point (~60 lines)
├── mytool/              # Library package (all business logic)
│   ├── mytool.go        # Core types + exported API
│   ├── mytool_test.go   # Unit tests (whitebox, table-driven)
│   └── integration_test.go  # Integration tests (guarded by testing.Short)
├── go.mod
├── go.sum
└── README.md
```

The library package name should match the tool name. Users import it as `github.com/you/mytool/mytool`.

## Template: main.go

```go
package main

import (
	"context"
	"flag"
	"fmt"
	"log/slog"
	"os"
	"time"

	"github.com/you/mytool/mytool"
)

func main() {
	// Define flags
	target := flag.String("target", "", "target to process (required)")
	timeout := flag.Duration("timeout", 10*time.Second, "operation timeout")
	verbose := flag.Bool("v", false, "verbose output")
	flag.Parse()

	// Validate required flags
	if *target == "" {
		fmt.Fprintln(os.Stderr, "error: -target is required")
		flag.Usage()
		os.Exit(1)
	}

	// Optional logger
	var logger *slog.Logger
	if *verbose {
		logger = slog.New(slog.NewTextHandler(os.Stderr, nil))
	}

	// Context with timeout
	ctx, cancel := context.WithTimeout(context.Background(), *timeout)
	defer cancel()

	// Call library
	result, err := mytool.Run(ctx, mytool.RunArgs{
		Target: *target,
		Logger: logger,
	})
	if err != nil {
		fmt.Fprintf(os.Stderr, "error: %v\n", err)
		os.Exit(1)
	}

	// Output only on success when there's something to show
	if result.Output != "" {
		fmt.Println(result.Output)
	}
}
```

**Key points:**
- Errors to stderr, useful output to stdout
- Exit 0 = success, exit 1 = failure
- No output on success is fine (scriptable: `if mytool -target foo; then ...`)
- Logger writes to stderr, never stdout

## Template: Library Package

```go
package mytool

import (
	"context"
	"fmt"
	"log/slog"
)

// RunArgs contains all parameters for Run.
// Use a struct — not positional args — so callers are explicit and
// new fields don't break existing code.
type RunArgs struct {
	Target string
	Logger *slog.Logger // nil = silent
}

// RunResult holds the outcome. Add methods for interpretation.
type RunResult struct {
	Output string
	Ok     bool
}

// Match returns whether the result is acceptable and a human-readable reason.
func (r RunResult) Match() (bool, string) {
	if r.Ok {
		return true, "target processed successfully"
	}
	return false, "target processing failed"
}

// Run executes the core logic. This is the primary API.
func Run(ctx context.Context, args RunArgs) (RunResult, error) {
	log := args.Logger
	if log == nil {
		log = slog.New(slog.NewTextHandler(nil, nil)) // discard
	}

	log.Info("processing", "target", args.Target)

	// Check context before doing work
	select {
	case <-ctx.Done():
		return RunResult{}, fmt.Errorf("cancelled: %w", ctx.Err())
	default:
	}

	// ... business logic here ...

	return RunResult{Output: args.Target, Ok: true}, nil
}
```

**Patterns to follow:**
- **Structured args**: `RunArgs{}` struct with named fields
- **Optional logger**: Accept `*slog.Logger`, discard if nil
- **Result types with methods**: `RunResult.Match()` returns `(bool, string)`
- **Context-first**: Always the first parameter
- **Type wrappers**: Wrap raw types for domain concepts (e.g., `type RecordType uint16` with `String()` and `Parse()` methods)

## Template: Tests

```go
package mytool

import (
	"context"
	"testing"
	"time"
)

func testContext(t *testing.T) context.Context {
	t.Helper()
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	t.Cleanup(cancel)
	return ctx
}

func TestRun(t *testing.T) {
	tests := []struct {
		name    string
		args    RunArgs
		wantOk  bool
		wantErr bool
	}{
		{
			name:   "valid target",
			args:   RunArgs{Target: "example.com"},
			wantOk: true,
		},
		{
			name:    "empty target",
			args:    RunArgs{Target: ""},
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			result, err := Run(testContext(t), tt.args)
			if (err != nil) != tt.wantErr {
				t.Fatalf("Run() error = %v, wantErr %v", err, tt.wantErr)
			}
			if err != nil {
				return
			}
			if result.Ok != tt.wantOk {
				t.Errorf("Run() Ok = %v, want %v", result.Ok, tt.wantOk)
			}
		})
	}
}
```

### Integration Tests

Put in a separate file with blackbox package name and `testing.Short()` guard:

```go
package mytool_test

import (
	"testing"

	"github.com/you/mytool/mytool"
)

func TestIntegration(t *testing.T) {
	if testing.Short() {
		t.Skip("skipping integration test in short mode")
	}
	// ... tests that hit real services ...
}
```

Run unit tests fast: `go test -short ./...`
Run all tests: `go test ./...`

## Functional Options (for Libraries)

When building a pure library (no CLI), use functional options for configuration:

```go
type Option func(*config)
type config struct {
	timeout    int
	cacheSize  int
}

func WithTimeout(seconds int) Option {
	return func(c *config) { c.timeout = seconds }
}

func Open(path string, opts ...Option) (*Thing, error) {
	cfg := config{timeout: 5} // defaults
	for _, o := range opts {
		o(&cfg)
	}
	// ...
}
```

Use this for libraries. For CLIs, prefer the `Args{}` struct pattern — it's simpler and more explicit.

## Checklist

When building a Go CLI, verify:

- [ ] `main.go` at root, ≤100 lines, only flag parsing + orchestration
- [ ] Business logic in sub-package, importable by others
- [ ] `flag` package only (no cobra/viper)
- [ ] `FooArgs{}` struct for function parameters
- [ ] `*slog.Logger` field (nil-safe) — no global loggers
- [ ] All I/O functions take `context.Context` as first arg
- [ ] Errors to stderr (`fmt.Fprintf(os.Stderr, ...)`)
- [ ] Exit codes: 0 success, 1 failure
- [ ] Silent on success unless output is the point
- [ ] Table-driven tests with `t.Run()` subtests
- [ ] `testing.Short()` guard on integration tests
- [ ] `t.Helper()` on all test helpers
- [ ] ≤2 external dependencies
- [ ] README with both CLI usage and library usage examples
- [ ] MIT or BSD license

## Anti-Patterns

**Don't do these:**
- ❌ `cobra.Command` for single-command tools
- ❌ `viper` for config (use flags or env vars directly)
- ❌ `cmd/mytool/main.go` structure (overkill for single binary)
- ❌ Global logger (`log.Println`)
- ❌ `log.Fatal` in library code (return errors, let caller decide)
- ❌ Printing to stdout on error
- ❌ Functions with 5+ positional parameters (use args struct)
- ❌ `interface{}` where a concrete type works
- ❌ Mocking everything (use real services in integration tests, `testing.Short()` to skip)
