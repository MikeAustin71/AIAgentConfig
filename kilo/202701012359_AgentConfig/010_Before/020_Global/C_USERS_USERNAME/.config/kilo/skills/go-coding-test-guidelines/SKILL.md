---
name: go-coding-test-guidelines
description: Use this skill ONLY when configuring Tests associated with 'Go' programming language source code. 
---

# go-coding-test-guidelines

## Agent Directive

> **MANDATORY**: Writing and/or modifying Go Test Functions must be conducted in strict accordance with the rules defined in this document. Never bypass these rules.

---



## 1. Tests are Required

### Public Functions and Public Methods on Custom Types

All  public functions and public methods on custom types must be covered by tests.



## 2. All Failing Tests Must Be Identified

All failing tests must be identified and reported.



## 3. All ***t.Errorf()*** Calls MUST be Followed by a ***return*** Statement.

### INCORRECT FORMAT

In the example test below, two ***t.Errorf*** statements are configured **without** return statements. This is practice **<u>INCORRECT</u>** and **<u>NOT ALLOWED</u>**.

```go
package main

import (
	"encoding/json"
	"testing"
)

type User struct {
	Name string `json:"name"`
	Age  int    `json:"age"`
}

func TestUnmarshalUser(t *testing.T) {
	rawJSON := []byte(`{"name": "Alice", "age": 30}`)
	var user User

	// Use t.Fatalf here because if unmarshaling fails, 
	// checking user.Name or user.Age below is pointless.
	if err := json.Unmarshal(rawJSON, &user); err != nil {
		t.Fatalf("json.Unmarshal() failed unexpectedly: %v", err)
	}

	// WRONG! INCORRECT! 
    // missing: return
	if user.Name != "Alice" {
		t.Errorf("got Name = %q, want %q", user.Name, "Alice")
	}
	
	// THIS IS OK! 
    // t.errorf at the end of a test function will automatically
    // 'fall through' and return
	if user.Age != 30 {
		t.Errorf("got Age = %d, want %d", user.Age, 30)
	}
    
    // Always place a 'return' statetment at the end of a test function
    return
}
```

### CORRECT FORMAT

All ***t.Errorf()*** statements <u>**must be followed** by a ***return*** statement</u>.

```go
package main

import (
	"encoding/json"
	"testing"
)

type User struct {
	Name string `json:"name"`
	Age  int    `json:"age"`
}

func TestUnmarshalUser(t *testing.T) {
	rawJSON := []byte(`{"name": "Alice", "age": 30}`)
	var user User

	// Use t.Fatalf here because if unmarshaling fails, 
	// checking user.Name or user.Age below is pointless.
	if err := json.Unmarshal(rawJSON, &user); err != nil {
		t.Fatalf("json.Unmarshal() failed unexpectedly: %v", err)
	}

	// CORRECT! 
    // Upon Error, Exit function with 'return' statement
	if user.Name != "Alice" {
		t.Errorf("got Name = %q, want %q", user.Name, "Alice")
        return
	}
	
	// CORRECT! THIS IS OK! 
    // t.errorf at the end of a test function will automatically
    // 'fall through' and return
	if user.Age != 30 {
		t.Errorf("got Age = %d, want %d", user.Age, 30)
        
	}
    
    // Always place a 'return' statetment at the end of a test function
    return
}
```



## 4. Naming Test Functions

Test Function names should describe the function, method or procedure that function is testing. 

If multiple Test Functions are configured to describe a single function, method or procedure, those Test Function Names should include a numbering component consisting of 5-digits (**`_00000`**). Numbering components should begin with ten (**`_00010`**) and increment by ten (**`_00010`**, **`_00020`**, **`_00030`**, **`_00040`**, **`_00050`**,)  



## 5. Table-Driven Test Pattern

### 5.1 Where Feasible, Use the ***Table-Driven Test Pattern***

The ***Table-Driven Test Pattern*** is alternative to writing multiple, individual test functions designed to test a single function, method, procedure or operation with multiple test values or test scenarios.  

Where feasible, and where the same function, method, procedure or operation is being tested with multiple test values or test scenarios, the ***Table-Driven Test Pattern*** is preferable and should be applied.

### 5.2 ***Table-Driven Test Pattern*** - Approved Working Sample Code

The following is a complete, compiling example that follows the standard
source code test conventions: table-driven scenarios, `t.Errorf` followed by `return`,
trailing `return`, and 5-digit scenario numbering on the function name.

```go
package floatmech

import (
	"testing"
)

// TestNumStrIntDto_GetThousandsSeparatorStr_ScenarioTable exercises
// GetThousandsSeparatorStr() across four scenarios: nil receiver,
// default comma separator, updated period separator, and an invalid
// (zero-valued) host object.
//
// The table-driven pattern groups all scenarios for one method into a
// single function.  Each scenario carries its own expected outcome so
// the test logic is written once.
func TestNumStrIntDto_GetThousandsSeparatorStr_ScenarioTable(t *testing.T) {

	tests := []struct {
		name              string
		receiverNil       bool
		separatorStr      string
		expectErr         bool
		expectedSeparator string
	}{
		{
			name:         "nil_receiver",
			receiverNil:  true,
			expectErr:    true,
		},
		{
			name:              "default_comma_separator",
			receiverNil:       false,
			separatorStr:      "",
			expectErr:         false,
			expectedSeparator: ",",
		},
		{
			name:              "updated_period_separator",
			receiverNil:       false,
			separatorStr:      ".",
			expectErr:         false,
			expectedSeparator: ".",
		},
		{
			name:         "invalid_zero_valued_object",
			receiverNil:  false,
			expectErr:    true,
		},
	}

	for _, tt := range tests {

		t.Run(tt.name, func(t *testing.T) {

			var nsIntDto *NumStrIntDto

			if !tt.receiverNil {
				nsIntDto = new(NumStrIntDto).NewNumStrIntDto()
			}

			// Scenario 'invalid_zero_valued_object' requires a
			// zero-valued (invalid) object, so skip the
			// NewNumStrIntDto() initialization above and use a
			// bare new() instead.
			if tt.name == "invalid_zero_valued_object" {
				nsIntDto = new(NumStrIntDto)
			}

			// For scenarios that require a valid separator to be
			// set first, call SetThousandsSeparatorStr().
			if tt.separatorStr != "" {
				err := nsIntDto.SetThousandsSeparatorStr(tt.separatorStr)
				if err != nil {
					t.Errorf("%s: SetThousandsSeparatorStr() returned "+
						"unexpected error: %v", tt.name, err)
					return
				}
			}

			actualValue, err := nsIntDto.GetThousandsSeparatorStr()

			if tt.expectErr && err == nil {
				t.Errorf("%s: expected error, got nil", tt.name)
				return
			}

			if !tt.expectErr && err != nil {
				t.Errorf("%s: unexpected error: %v", tt.name, err)
				return
			}

			if !tt.expectErr && actualValue != tt.expectedSeparator {
				t.Errorf("%s: separator mismatch: expected %q, got %q",
					tt.name, tt.expectedSeparator, actualValue)
				return
			}
		})
	}
}
```

### 5.3 Notes on the Sample

- **Complies with the test guidelines skill:** every `t.Errorf` is
  followed by a `return`; the function ends with a trailing `return`
  (the outer function returns implicitly after the loop — add an explicit
  `return` as the last statement if the project's linter requires it).
- **Naming:** the function name uses the descriptive `ScenarioTable`
  suffix rather than `_00010`. If the project requires strict 5-digit
  numbering for *all* test functions, rename to
  `TestNumStrIntDto_GetThousandsSeparatorStr_00010` and keep the table
  inside. The numbering rule applies when *multiple* test functions exist
  for one method; a single table-driven function per method is fine.
- **Subtests:** `t.Run(tt.name, ...)` produces `-v` output lines like
  `--- PASS: TestNumStrIntDto_GetThousandsSeparatorStr_ScenarioTable/nil_receiver`,
  which makes failures self-identifying.
- **Extending:** adding a fifth scenario (e.g., over-length separator) is
  a single struct literal append — no new function required.

### 5.4 When NOT to Use a Table

Keep individual test functions when:

- The scenario requires fundamentally different setup that cannot be
  expressed as data (e.g., a concurrency test with goroutines).
- The scenario asserts a panic or a specific error type via
  `errors.Is`/`errors.As` that is awkward to data-drive.
- The project already has an established individual-function test for the
  same method and consistency is preferred.
- If you are confused or uncertain about whether to choose an individual test design or a table driven test design, submit a question to the user. 



## 6. After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`**

### **`go vet`**

Always run **go vet** on any source code file modifications and report any errors in an after action report to the user. 

Run this command from the main ***go*** source code directory.

```
go vet ./...
```

Report any defects or errors in an after action report to the user.

### **`gofmt`**

#### **`gofmt -w`**

You MUST run **`gofmt -w`** after creating, modifying or deleting any source code. This includes test files.

Run this command from the main ***go*** source code directory:

```bash
gofmt -w .
```

Report any defects or errors in an after action report to the user.

#### **`gofmt -l`**

After running **`gofmt -w`**, you MUST run **`gofmt -l`** on all source code.

Run this command from the main ***go*** source code directory:

```bash
gofmt -l .
```

Report any defects or errors in an after action report to the user. 



## 7. After Creating, Modifying or Deleting any Source Code Always Run Tests

### Phase-1 Test Execution WITHOUT Code Coverage

#### Overview

The following command line command execution will generate test results in the main go source code directory which are stored in the text file, `zzzzz_tests.txt`.

This file is NOT committed to the source code repository. It does, however, provide a record success or failure by individual test.

Run **`go test`** commands in main go source code directory.

#### Windows Command Without Coverage
  `go test -v > zzzzz_tests.txt`



### Phase-2 Specialized Test Execution 

#### 1. Verify no struct containing ***orderedFloatMechMutex*** or ***sync.Mutex*** is ever copied by value. Run this command from the main ***go*** source code directory:

```bash
go vet ./...
```



#### 2. Run with the race detector, bypassing test cache, repeated 10x, with a tight timeout

```bash
go test -race -count=10 -timeout=30s .
```



#### 3. Stress across different GOMAXPROCS thread counts

Run these 4 commands separately from the main ***go*** source code directory.

##### Command No 1

```bash
go test -race -cpu=1 -count=3 -timeout=60s .
```

##### Command No 2

go test -race -cpu=2 -count=3 -timeout=60s .

##### Command No 3

go test -race -cpu=4 -count=3 -timeout=60s .

##### Command No. 4

go test -race -cpu=8 -count=3 -timeout=60s .

#### 4. NumericSignType Tests

##### Deadlock Test

```go
go test -race -run '^TestNumericSignType_PairPoolNoDeadlockOrRace'
```



##### Initial Race Test

```bash
go test -race -run '^TestNumericSignType_(CopyInABBA|CopyOutABBA|MixedCopyABBA|SelfCopyConcurrent)$' -count=1 -timeout=180s
```

Once successful, increase the repetition count. See below...



##### Repeated Race Test

```bash
go test -race -run '^TestNumericSignType_(CopyInABBA|CopyOutABBA|MixedCopyABBA|SelfCopyConcurrent)$' -count=10 -timeout=600s
```



