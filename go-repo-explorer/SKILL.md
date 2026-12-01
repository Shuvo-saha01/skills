---
name: go-repo-explorer
description: Understand an unfamiliar Go codebase by mapping its architecture first, then running Go diagnostics with that context. Use whenever the user mentions a new, inherited, or unfamiliar Go/Golang repo, or asks to explore, understand, or check a Go project, even if they don't say "architecture" or "diagnostics".
---

# Go Repo Explorer

Understand the project first, then check it. Findings from the diagnostic tools mean much more when you already know what the code is for and how it is laid out.

Do not modify any source files. Write notes to `.explore/` in the repo root.

## Phase 1: Map the architecture

Read the code, not just the file names. Start with `go.mod`, the README, and the `main` packages, then follow the code outward. Useful commands: `go list ./...`, `go list -deps ./cmd/...`, and grep for `go func`, `chan `, `http.Handle`, `sql.Open`.

Write `.explore/ARCHITECTURE.md` covering:

1. **Purpose:** what the project does, in 2-3 sentences.
2. **Entry points:** each `main` package and how the program starts.
3. **Packages:** one line per package saying what it owns, and which packages depend on which.
4. **Main flow:** how a request or input travels from entry to output.
5. **External boundaries:** databases, network calls, filesystem, config and environment.
6. **Concurrency:** where goroutines, channels, and locks are used.

Describe what the code does today. Do not judge it yet. If something is unclear, say "unclear" instead of guessing.

add .explore to .gitignore, .dockerignore and exclude from any backup mechanism 

## Phase 2: Run the diagnostics

Run these from the repo root, in this order. If `go build` fails, stop and report why before running the rest.

```bash
go build ./...
go vet ./...
go test -race -cover ./...
staticcheck ./...
golangci-lint run
govulncheck ./...
```

If a tool isn't installed, say so and give the install command. Don't skip it silently.

For each result, use `ARCHITECTURE.md` to explain it: which part of the system the problem is in, and how much it matters there. Separate real problems from noise. A finding in the request path matters more than one in a dev-only helper.

## Output

Finish with a short summary in chat:
- What the project is (one paragraph).
- Which diagnostics passed, which found problems, and which were skipped.
- The top problems, each tied to a package and its role in the architecture.

Stop there. Don't fix anything or go hunting for more bugs unless the user asks.
