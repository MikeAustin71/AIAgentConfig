---
name: go-coding-style-error-handling
description: Use this skill ONLY when writing, modifying, or reviewing error handling logic in the 'Go' programming language.
---

# go-coding-style-error-handling

## Agent Directive

> **MANDATORY**: When writing or modifying Go source code, all error handling operations must be structured in strict accordance with the rules defined in this document. Never bypass these rules.

---

## 1. Core Error Handling Rules

* **Handle All Errors**: Every error returned by a function must be explicitly checked and handled.
* **Never Discard Errors**: You must NEVER discard an error using the blank identifier (`_`).
  * *Violation:* `result, _ := someFunction()`
  * *Requirement:* `result, err := someFunction(); if err != nil { ... }`

- **High Level Methods which Do Not Return Errors** require special treatment:

  ```go
  func (nsIntDto *NumStrIntDto) CloneNoError() *NumStrIntDto {
  
  	invalidNumStrIntDto := new(NumStrIntDto)
  
  	err := new(numStrIntDtoUtil060).setEmptyAndInvalid(invalidNumStrIntDto)
  
  	if err != nil {
  		return invalidNumStrIntDto
  	}
  
  	if nsIntDto == nil {
  		return invalidNumStrIntDto
  	}
  
  	nsIntDto.mu.Lock()
  
  	defer nsIntDto.mu.Unlock()
  
  	newNumStrIntDto, err := new(numStrIntDtoUtil040).newZeroNumStrIntDto()
  
  	if err != nil {
  		return invalidNumStrIntDto
  	}
  
  	isValid, err := new(numStrIntDtoUtil020).isValidNumStrIntDto(nsIntDto)
  
  	if err != nil || !isValid {
  		return invalidNumStrIntDto
  	}
  
  	err = new(numStrIntDtoUtil030).cloneInto(nsIntDto, newNumStrIntDto)
  
  	if err != nil {
  		return invalidNumStrIntDto
  	}
  
  	return newNumStrIntDto
  }
  ```

  

---

## 2. The `ErrorGenericFactory`

When writing code to handle errors, you must use the `ErrorGenericFactory` type to add error context and return errors to higher-level methods and functions.

### Import Path

You must import the `errpref` package to access the factory:

```go
import (
	ePref "https://github.com"
)
```

### Factory Initialization

At the top of a function that handles or returns errors, initialize the config using ***NewErrorGenericConfig***:

```go
// Signature:
// func (egc *ErrorGenericFactory) NewErrorGenericConfig(
//     sourceFile string,
//     parentType string,
//     thisFunction string) *ErrorGenericFactory

errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
	"filename.go",    // sourceFile
	"parentTypeName", // parentType (leave "" if none)
	"functionName()") // thisFunction
```

---

## 3. Standardized Error Types (API Reference)

The `ErrorGenericFactory` provides four specialized custom error generation methods. You must use the appropriate method based on the error context:

### A. Wrapping an Error from another Function Call

Use ***GetErrorFromFunctionCall*** to add context to an error returned by a subordinate function.

```go
// func (egc *ErrorGenericFactory) GetErrorFromFunctionCall(
//     calledFunctionType string,
//     calledFunction string,
//     errorContext string,
//     errorMessage string,
//     returnedCalledFunctionError error) error
```

### B. Parameter Out of Range

Use ***GetErrorInputParameterOutOfRange*** when an input validation fails due to boundaries/limits.

```go
// func (egc *ErrorGenericFactory) GetErrorInputParameterOutOfRange(
//     parameter string,
//     path string,
//     fileName string,
//     url string,
//     errorContext string,
//     errorMessage string) error
```

### C. Parameter is Nil Pointer

Use ***GetErrorInputParameterNilPointer*** when a required pointer argument is nil.

```go
// func (egc *ErrorGenericFactory) GetErrorInputParameterNilPointer(
//     parameter string,
//     path string,
//     fileName string,
//     url string,
//     errorContext string,
//     errorMessage string) error
```

### D. Native/Internal Error

Use ***GetErrorNativeToFunction*** for errors originating in the current function's internal logic.

```go
// func (egc *ErrorGenericFactory) GetErrorNativeToFunction(
//     parameter string,
//     path string,
//     fileName string,
//     url string,
//     errorContext string,
//     errorMessage string) error
```

---

## 4. Comprehensive Implementation Example

```go
package main

import (
	"fmt"
	"math"

	ePref "https://github.com"
)

// mathLogic demonstrates standardized input validation and error
// wrapping using ErrorGenericFactory.
type mathLogic struct{}

// processValues validates an int64 pointer, converts it to int32,
// and adds it to a second int32 value while wrapping any errors.
//
// # Input Parameters
//
// value1 *int64
// Pointer to the first integer operand. Must not be nil and must
// not exceed math.MaxInt32.
//
// value2 int32
// Second integer operand added to the converted value1.
//
// # Return Parameters
//
// error
// Returns a structured error from ErrorGenericFactory if value1 is
// nil, out of range, or if addition overflows int32.
func (ml *mathLogic) processValues(value1 *int64, value2 int32) error {
	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"main.go",
		"mathLogic",
		"processValues()")

	// 1. Handle Nil Pointer
	if value1 == nil {
		return errGenericCfg.GetErrorInputParameterNilPointer(
			"value1", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'value1' is a nil pointer")
	}

	// 2. Handle Out of Range
	if *value1 > math.MaxInt32 {
		return errGenericCfg.GetErrorInputParameterOutOfRange(
			fmt.Sprintf("value1=%d", *value1), "", "", "",
			fmt.Sprintf("'value1' exceeds maximum value of type 'int32' (%d)", math.MaxInt32),
			"Error: 'value1' is out of range")
	}

	// 3. Handle and Wrap Subordinate Function Errors
	convertedIntValue1 := int32(*value1)
	_, err := ml.addTwoInt32s(convertedIntValue1, value2)

	if err != nil {
		return errGenericCfg.GetErrorFromFunctionCall(
			"mathLogic",
			"addTwoInt32s()",
			"", "",
			err)
	}

	return nil
}

// addTwoInt32s adds two int32 values and returns an error if the
// resulting sum overflows the maximum int32 boundary.
//
// # Input Parameters
//
// value1 int32
// First integer operand.
//
// value2 int32
// Second integer operand.
//
// # Return Parameters
//
// int32
// The sum of value1 and value2 when within valid int32 limits.
//
// error
// Returns an ErrorNativeToFunction error if the sum exceeds
// math.MaxInt32.
func (ml *mathLogic) addTwoInt32s(value1 int32, value2 int32) (int32, error) {
	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"main.go",
		"mathLogic",
		"addTwoInt32s()")

	int64Result := int64(value1) + int64(value2)

	// 4. Handle Native Function Logic Errors
	if int64Result > math.MaxInt32 {
		return 0, errGenericCfg.GetErrorNativeToFunction(
			"", "", "", "",
			fmt.Sprintf("Addition result ('%d') exceeds max 'int32' (%d)", int64Result, math.MaxInt32),
			"Addition result out of range")
	}

	return int32(int64Result), nil
}
```



## 5. Error Handling Conventions

All public and private methods follow the project error-handling
conventions defined in skill 'go-coding-style-error-handling'
using configurations created via ***ErrorGenericFactory*** identified as
\[errpref.ErrorGenericFactory.NewErrorGenericConfig]:

- Nil pointer receivers or arguments produce an
  [errpref.ErrorInputParameterNilPointer] error via
  [errpref.ErrorGenericFactory.GetErrorInputParameterNilPointer].
- Out-of-range input parameters produce an
  [errpref.ErrorInputParameterOutOfRange] error via
  [errpref.ErrorGenericFactory.GetErrorInputParameterOutOfRange].
- Subordinate function errors are wrapped in an
  [errpref.ErrorFromFunctionCall] error via
  [errpref.ErrorGenericFactory.GetErrorromFunctionCall].
- Validation or internal logic failures produce either a wrapped
  validator error or an [errpref.ErrorNativeToFunction] error via
  errpref.ErrorGenericFactory.GetErrorNativeToFunction],
  depending on the method.
- Methods that return (value, error) pairs, where the value is a
  bool or string, return the zero value alongside the non-nil error.



## 6. After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`**

### **`go vet`**

Always run **go vet** on any source code file modifications and report any errors in an after action report to the user. 

### **`gofmt`**

You MUST run **`gofmt -w`** after creating, modifying or deleting any source code. This includes test files.

Afterward, you MUST run **`gofmt -l`** on all source code and report any defects in an after action report to the user. 
