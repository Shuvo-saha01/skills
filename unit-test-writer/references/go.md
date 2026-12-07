# Go testing reference

Read this when the target code is Go (`go.mod` present).

## Setup and conventions
- Test files: `<name>_test.go` next to the source file.
- Package: use the external package `<pkg>_test` when testing exported functions; use the same package only when the target is unexported.
- Check `go.mod` for `github.com/stretchr/testify`. If present, use `require`/`assert`. If absent, use the standard library only (`if got != want { t.Errorf(...) }`); do not add dependencies.
- Compare errors with `errors.Is` / `errors.As`, not string matching, when the function wraps or returns sentinel errors.
- Use `reflect.DeepEqual` or `cmp.Diff` (if `go-cmp` is already a dependency) for slices, maps, and structs.
- Use `t.Helper()` in helper functions, `t.Cleanup` for teardown, `t.TempDir()` for files.

## Table-driven template
```go
func TestParseAge(t *testing.T) {
	tests := []struct {
		name    string
		input   string
		want    int
		wantErr bool
	}{
		{name: "valid age", input: "25", want: 25},
		{name: "lower boundary", input: "18", want: 18},
		{name: "empty string", input: "", wantErr: true},
		{name: "negative", input: "-1", wantErr: true},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ParseAge(tt.input)
			if (err != nil) != tt.wantErr {
				t.Fatalf("err = %v, wantErr %v", err, tt.wantErr)
			}
			if got != tt.want {
				t.Errorf("got %d, want %d", got, tt.want)
			}
		})
	}
}
```
Use `t.Parallel()` only when cases are fully independent and the loop variable is safe (Go 1.22+ scopes it per iteration; on older versions copy `tt := tt`).

## Edge-case checklist for Go
| Type | Always try |
|---|---|
| Integers | 0, -1, 1, `math.MaxInt64`, `math.MinInt64`, overflow on add/multiply, divide by zero (panics for ints) |
| Floats | 0, -0, `NaN`, `+Inf`, `-Inf`, precision (0.1+0.2) |
| Strings | empty, one rune, whitespace only, multi-byte runes/emoji, invalid UTF-8, very long; remember `len` counts bytes not runes |
| Slices/maps | `nil` vs empty (they behave differently in `reflect.DeepEqual` and JSON), one element, duplicates, large, nil element inside |
| Pointers/interfaces | `nil` pointer, nil interface vs interface holding a nil pointer |
| Structs | zero value, partially filled |
| Errors | every returned error, wrapped errors, `nil` error with zero value result |
| Time | zero `time.Time`, leap day, DST, different time zones, monotonic clock effects |
| `context` | already-cancelled context, deadline exceeded, cancel mid-operation |
| Channels/goroutines | closed channel, nil channel, unbuffered blocking, goroutine leak |

## Dependencies and fakes (Tier 2)
- Go convention: depend on small interfaces and pass hand-written fakes. Do not introduce a mocking framework unless one is already in `go.mod` (`gomock`, `mockery`, etc.).
- If the function takes a concrete dependency and cannot be faked without changing source, do not change the source. Test what is testable and list the limitation under "Not covered".
- Clock: if the function accepts a `func() time.Time` or a clock interface, inject a fixed time. If it calls `time.Now()` directly, avoid asserting on exact time values.
- HTTP: use `net/http/httptest` (`httptest.NewServer`, `httptest.NewRecorder`).
- Database: prefer an in-memory fake of the repository interface; only use a real DB if the project's existing tests already do.

## Tier 3 techniques
- **Fuzz** (Go 1.18+):
```go
func FuzzDecode(f *testing.F) {
	f.Add([]byte("seed"))
	f.Fuzz(func(t *testing.T, data []byte) {
		out, err := Decode(Encode(data))
		if err != nil || !bytes.Equal(out, data) {
			t.Errorf("round trip failed for %q", data)
		}
	})
}
```
  Running `go test` executes only the seed corpus, which is what you want for the single report run. Do not run long fuzzing sessions unless asked.
- **Concurrency:** write a test that calls the function from many goroutines with `sync.WaitGroup`, and run with `-race`.

## Commands
Run only the new tests, with coverage:
```bash
go test ./path/to/pkg -run 'TestName|TestOther' -v -cover -coverprofile=/tmp/cover.out
```
Per-function coverage of the target (read-only analysis, still counts as part of the single run):
```bash
go tool cover -func=/tmp/cover.out | grep '<FunctionName>'
```
List uncovered lines of the target by viewing `go tool cover -html` output is not needed; report the function's coverage percentage and the branches you know are untested from reading the code.

For concurrency tests add `-race`. If `go` is not installed or modules cannot be resolved, do not install anything; report "could not run".
