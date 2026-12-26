---
name: go-range-loops
description: Enforces modern Go (1.22+) "for range" loop syntax instead of legacy C-style "for i := 0; i < n; i++" loops across all Go range scenarios (integers, slices, arrays, array pointers, strings/runes, maps, channels, function iterators, and stdlib sequences). Use whenever writing, editing, reviewing, or refactoring any Go (.go) file that contains loops.
license: MIT
metadata:
  category: development
  language: go
  min_go_version: "1.22"
---

# Modern Go `range` Loops (Go 1.22+)

## Agent Directive

> When writing or refactoring Go code targeting Go 1.22 or newer:
> 
> 1. **NEVER** emit C-style index loops (`for i := 0; i < n; i++`) for simple 0-based counting or container traversal.
> 2. **ALWAYS** use `for ... := range ...` (or `for range ...` when the loop variable is unused).
> 3. **NEVER** add `v := v` loop-variable shadowing inside loops—since Go 1.22, every loop iteration allocates fresh variables automatically.
> 4. **ALWAYS** omit a trailing blank identifier (`for i := range x`, not `for i, _ := range x`).

---

## Quick Translation Reference

```go
// ❌ Avoid (pre-Go 1.22 style)
for i := 0; i < n; i++ {
    process(i)
}
for i := 0; i < 5; i++ {
    retry()
}
for i := 0; i < len(items); i++ {
    items[i] = normalize(items[i])
}

// ✅ Preferred (Go 1.22+)
for i := range n {
    process(i)
}
for range 5 {
    retry()
}
for i := range items {
    items[i] = normalize(items[i])
}
```

---

## All `range over` Scenarios & Examples

### 1. Integers (`int`, typed integers, untyped integer constants) — Go 1.22+

Ranging over an integer `n` produces values `0` through `n - 1`. If `n <= 0`, the loop body executes 0 times. At most **1** iteration variable is permitted.

```go
// 1 variable: index 0..n-1 (type matches n, or int for untyped constants)
for i := range 10 {
    fmt.Println(i) // 0, 1, ..., 9
}

// 0 variables: repeat N times without declaring a throwaway variable
for range attempts {
    if tryConnect() {
        break
    }
}

// Typed integer range (i has type uint8)
var limit uint8 = 4
for i := range limit {
    fmt.Printf("%T: %d\n", i, i)
}

// Assigning into a preexisting typed variable
var idx int64
for idx = range 5 {
    fmt.Println(idx)
}
```

---

### 2. Slices (`[]E`)

Up to 2 iteration variables: `(index int, value E)`. Safe on `nil` slices (0 iterations). Remember that `v` is a **copy** of each element; mutate elements via `s[i]`.

```go
nums := []int{10, 20, 30}

// Index and value
for i, v := range nums {
    fmt.Println(i, v)
}

// Index only (use this for in-place mutation)
for i := range nums {
    nums[i] *= 2
}

// Value only
for _, v := range nums {
    fmt.Println(v)
}

// Zero variables (e.g., execute once per element)
for range nums {
    count++
}
```

---

### 3. Arrays (`[N]E`) and Pointers to Arrays (`*[N]E`)

Arrays and pointers to arrays behave like slices.

```go
arr := [3]string{"a", "b", "c"}
ptr := &arr

// Value array (index + copy of element)
for i, v := range arr {
    fmt.Println(i, v)
}

// Pointer to array (index + value)
for i, v := range ptr {
    fmt.Println(i, v)
}

// Index only or 0 variables (constant length: array is NOT copied/evaluated)
for i := range arr {
    arr[i] = strings.ToUpper(arr[i])
}
for range ptr {
    steps++
}
```

> **Note:** If `ptr` is a `nil` pointer to `[N]E`, ranging with 0 or 1 variable (`for i := range ptr` or `for range ptr`) does **not** dereference `ptr` or panic because `len(ptr)` is constant. Ranging with 2 variables (`for i, v := range ptr`) will panic if `ptr == nil`.

---

### 4. Strings (`string` and named string types)

Ranging directly over a `string` decodes **UTF-8 Unicode code points (`rune`)**, not raw bytes. Invalid UTF-8 bytes yield `utf8.RuneError` (`0xFFFD`) and advance 1 byte.

```go
text := "Go🚀"

// Starting byte index (int) + decoded rune (int32)
for byteIdx, r := range text {
    fmt.Printf("byte %d: %c\n", byteIdx, r)
}

// Starting byte index of each rune
for byteIdx := range text {
    fmt.Println(byteIdx)
}

// Rune only
for _, r := range text {
    fmt.Printf("%U ", r)
}

// Count runes (execute once per UTF-8 code point)
runes := 0
for range text {
    runes++
}
```

#### Raw Byte Iteration on Strings
Do **not** replace a byte-indexing loop with `for i, r := range s` if the algorithm requires raw `byte` values (`uint8`) instead of UTF-8 runes. Use one of these instead:

```go
// Option A: Range over len(s) and index s[i] (raw byte)
for i := range len(text) {
    b := text[i] // byte
    processByte(b)
}

// Option B: Range over []byte(s) (compiler avoids copying when non-escaping)
for i, b := range []byte(text) {
    processByteAt(i, b)
}
```

---

### 5. Maps (`map[K]V`)

Up to 2 iteration variables: `(key K, value V)`. Order is **randomized**. Safe on `nil` maps (0 iterations) and safe to `delete(m, k)` during iteration.

```go
ages := map[string]int{"alice": 30, "bob": 25}

// Key and value
for k, v := range ages {
    fmt.Println(k, v)
}

// Key only (preferred over `for k, _ := range ages`)
for k := range ages {
    fmt.Println(k)
}

// Value only
for _, v := range ages {
    total += v
}

// Zero variables
for range ages {
    entries++
}
```

> **Tip:** To empty a map, use the built-in `clear(m)` rather than looping with `delete`.

---

### 6. Channels (`chan E`, `<-chan E`)

Receives values until the channel is closed. At most **1** iteration variable is permitted. Send-only channels (`chan<- E`) cannot be ranged over. A `nil` channel blocks forever.

```go
// 1 variable: consume values until ch is closed
for msg := range ch {
    handle(msg)
}

// 0 variables: drain or wait for signals until ch is closed
for range doneCh {
    ackCount++
}
```

---

### 7. Function Iterators (`iter.Seq`, `iter.Seq2`, 0-arg `yield`) — Go 1.23+

Go 1.23+ allows `range` over functions matching one of three signatures (`yield` cannot be variadic):

1. `func(yield func() bool)` — 0 values
2. `func(yield func(V) bool)` (`iter.Seq[V]`) — 1 value
3. `func(yield func(K, V) bool)` (`iter.Seq2[K, V]`) — 2 values

#### Consuming Function Iterators

```go
// 0-value iterator: func(yield func() bool)
for range repeatUntilTimeout {
    work()
}

// 1-value iterator: iter.Seq[V]
for v := range fibonacci(100) {
    fmt.Println(v)
}
for range fibonacci(100) { // 0 variables also allowed
    count++
}

// 2-value iterator: iter.Seq2[K, V]
for k, v := range myMap.OrderedPairs() {
    fmt.Println(k, v)
}
for k := range myMap.OrderedPairs() { // 1st value only
    fmt.Println(k)
}
for _, v := range myMap.OrderedPairs() { // 2nd value only
    fmt.Println(v)
}
```

#### Implementing Custom Iterators

Always check the boolean returned by `yield`; if `false` (caused by `break` or `return` in the caller's loop), stop immediately and do not call `yield` again.

```go
import "iter"

func Countdown(from int) iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := range from {
            if !yield(from - i) {
                return
            }
        }
    }
}
```

*(If two iterators must be stepped in lockstep rather than nested, use `iter.Pull` / `iter.Pull2` and always `defer stop()`.)*

---

### 8. Standard Library Iterators (Go 1.23–1.26+)

Prefer built-in standard library iterators over manual index/allocation loops when targeting the corresponding Go version:

```go
import (
    "maps"
    "reflect"
    "slices"
    "strings"
)

// slices (Go 1.23+)
for i, v := range slices.Backward(items) { // reverse iteration
    fmt.Println(i, v)
}
for chunk := range slices.Chunk(items, 4) { // batching without manual index math
    processBatch(chunk)
}
for v := range slices.Values(items) {
    use(v)
}

// maps (Go 1.23+)
for k := range maps.Keys(m) {
    useKey(k)
}
for v := range maps.Values(m) {
    useVal(v)
}

// strings & bytes zero-alloc iterators (Go 1.24+)
for line := range strings.Lines(body) {
    parseLine(line)
}
for part := range strings.SplitSeq(csv, ",") {
    handleCol(part)
}
for word := range strings.FieldsSeq(sentence) {
    handleWord(word)
}

// reflect iterators (Go 1.26+)
for sf, fv := range reflect.ValueOf(cfg).Fields() {
    fmt.Println(sf.Name, fv.Interface())
}
```

---

### 9. Assignment Forms & Addressable Targets

The left-hand side of `range` accepts either `:=` (short variable declaration) or `=` (assignment into preexisting variables, struct fields, slice elements, or map index expressions):

```go
// Preexisting variable or struct field
var totalIdx int
for totalIdx = range 3 {
    fmt.Println(totalIdx)
}

// Map or slice element as target (evaluated once per iteration)
out := make([]int, len(in))
for i, out[i] = range in {
}
```

---

## When NOT to Convert to `range` (Keep 3-Clause `for`)

Do **not** force `range` if a loop has non-standard progression or mutates its own bounds. Keep a traditional `for init; cond; post` loop when:

* **Step size is not 1:** `for i := 0; i < n; i += 2` or `for step := 1; step < n; step *= 2`
* **Start is non-zero with explicit index bounds** where shifting indices hurts clarity: `for i := start; i < end; i++`
* **The upper bound or loop index changes inside the body:**
  ```go
  // Queue grows during iteration, or index is adjusted after slice removal
  for i := 0; i < len(queue); i++ {
      if needsMore(queue[i]) {
          queue = append(queue, extra...)
      }
  }
  ```
* **Multi-variable pointer/two-index convergence:** `for l, r := 0, len(s)-1; l < r; l, r = l+1, r-1`

---

## Verification Checklist

Before finishing any Go task:

1. Check `go.mod` to confirm the module's Go version is `1.22` or higher (and `1.23+` / `1.24+` / `1.26+` before using iterators from those versions).
2. Inspect all newly written or modified `for` loops to ensure no simple `for i := 0; i < x; i++` remains.
3. Run `go test ./...` and `go vet ./...`. If using Go 1.26+, you can also verify modernization rules with `go fix -diff ./...`.