---
name: go-isvalid-methods
description: Use this skill ONLY when configuring IsValid, IsValidNoError, IsValidOnError, methods on custom types. 

---



# IsValid Methods: IsValidNoError(), IsValidOnError() Method Configuration Guidelines

## Agent Directive

> **MANDATORY**: All public custom types, they will require a minimum of two types methods designed to test the state of their underlying structures and data elements. Those two public methods will be named ***IsValidNoError()*** and ***IsValidOnError()***.  
>
> The actual validation operation will be carried out by a private helper method named ***isValidOnError[Name of Parent Type\]()*** located in a lower-tier source code file. Public methods ***IsValidNoError()*** and ***IsValidOnError()*** will call the same private ***isValidOnError[Name of Parent Type\]()*** method to perform the actual validation operation. Each validation operation performed by  ***isValidOnError[Name of Parent Type\]()*** will be uniquely customized to the design parameters of the parent public custom type. Private helper method ***isValidOnError[Name of Parent Type\]()*** will always be configured on a separate private custom type located in a separate lower-tier source code file. Private helper method ***isValidOnError[Name of Parent Type\]()*** will always return both a boolean value and an error.
>
> The method name ***IsValid()*** is deprecated and should be renamed ***IsValidNoError()*** or ***IsValidOnError()*** depending on the method signature.
>
> > Never bypass these rules.
> >
>



## 1. Background

Public custom types require a means of quickly verifying the state of internal member variables and recent internal operational results. This function will be carried out by two public methods on the subject custom type: ***IsValidNoError()*** and ***IsValidOnError()***.

### ***IsValidNoError()***

Public method ***IsValidNoError()*** will return a boolean value of ***true*** or ***false*** signaling whether the state of the parent custom type instance is valid (return value = ***true***), or invalid (return value = ***false***). This method, as its name implies, will NOT return an error.

 ***IsValidNoError()*** will always call private helper method ***isValidOnError[Name of Parent Type\]()*** on a separate private custom type in a separate source code file to perform the actual validation operation.

#### Example Function Signature for ***IsValidNoError()***:

```go
func (df *DecimalFloat) IsValidNoError() bool
```



### ***IsValidOnError()***

Public method ***IsValidOnError()*** will perform the parent custom type validation identical to that performed by method ***IsValidNoError()***. However, ***IsValidOnError()*** will return both a boolean value, signaling valid or invalid, as well as an ***error***.

If the current instance of the parent custom type is in a valid state, ***IsValidOnError()*** will always return a boolean value of ***true*** with a returned ***error*** set to 'nil'.

If the current instance of the parent custom type is in an invalid state, ***IsValidOnError()*** will always return a boolean value of ***true*** with returned valid ***error*** containing an error message identifying the defect which triggered the invalid state evaluation.

### Example Function Signature for ***IsValidOnError()***:

```go
func (df *DecimalFloat) IsValidOnError() (bool, error)
```



### ***IsValid()***

The method name ***IsValid()*** is deprecated and should be renamed ***IsValidNoError()*** or ***IsValidOnError()*** depending on the method signature. When renaming a method, be sure to rename all references in source code, source code comments, tests and test comments.

## 2. Concurrency, Parallelism and Thread Safety

### 2.1 Architectural Design Goals

The architectural design goals of **Concurrency**, **Parallelism** and **Thread Safety** are addressed through the integration of two private custom types:

- **orderedFloatMechMutex** - Encapsulates a ***sync.Mutex*** object
- **lockOpsFloatMechMutex** - Coordinates low-level locking and unlocking operations for pairs of ***orderedFloatMechMutex*** objects

### 2.2 Definition of Terms: Concurrency, Parallelism and Thread Safety

#### 2.2.1 Concurrency

Concurrency in software development is the practice of structuring a program so multiple tasks make progress during overlapping time periods, even on a single CPU, by interleaving their execution.

### 2.2.2 Parallelism

Parallelism in software development refers to executing multiple tasks simultaneously—typically across multiple CPU cores—to improve performance, speed, and throughput in compute‑intensive or multi-version development workflows.

##### 2.2.3 Thread Safety

**Thread safety** refers to the property of a function, class, method, or data structure that ensures it can be accessed or modified by multiple threads **concurrently without causing incorrect behavior, race conditions, or data corruption**

### 2.3 Private Custom Type: ***orderedFloatMechMutex***

Encapsulates a ***sync.Mutex*** object and provides a unique ***Identifier (id)*** for each instance of ***orderedFloatMechMutex***. This ***id*** ensures correct processing sequence for mutex locking and unlocking operations.

#### 2.3.1 ***orderedFloatMechMutex*** Source Code

```go
// Source Code File: orderedFloatMechMutex_0001000.go
package floatmech

import (
	"sync"
	"sync/atomic"
)

// nextOrderedFloatMechMutexID generates globally unique, non-zero
// lock-ordering identifiers for orderedFloatMechMutex instances.
var nextOrderedFloatMechMutexID atomic.Uint64

// orderedFloatMechMutex wraps a sync.Mutex together with an
// immutable, lazily-initialized unique ID so multiple mutexes can
// always be acquired in a globally consistent order without relying
// on memory addresses or reflection.
type orderedFloatMechMutex struct {
	mu sync.Mutex
	id atomic.Uint64
}

// Lock acquires the underlying sync.Mutex and engages a lock.
//
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// None.
func (om *orderedFloatMechMutex) Lock() {
	om.mu.Lock()
}

// Unlock releases the underlying sync.Mutex lock.
//
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// None.
func (om *orderedFloatMechMutex) Unlock() {
	om.mu.Unlock()
}

// lockID returns the permanent, unique, non-zero lock-ordering
// identifier for this orderedFloatMechMutex.  Zero-initialized
// instances are atomically assigned an ID on first call.
//
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// uint64
// The returned uint64 contains the ID encapsulated in the
// orderedFloatMechMutex instance.
func (om *orderedFloatMechMutex) lockID() uint64 {

	if id := om.id.Load(); id != 0 {
		return id
	}

	newID := nextOrderedFloatMechMutexID.Add(1)

	// If om.id = 0 - assign om.id the new value of 'newID'
	if om.id.CompareAndSwap(0, newID) {
		return newID
	}

	return om.id.Load()
}

```

#### 2.3.2 ***orderedFloatMechMutex*** Usage

```go
// Example: Public Custom Type configured with a orderedFloatMechMutex
type DecimalFloat struct {
	mu                     orderedFloatMechMutex // Encapsulates sync.Mutex
	val                    *big.Float
	isValid                bool
	targetFractionalDigits uint
	prec                   uint
	mode                   big.RoundingMode

...
    
}
```



#### 2.3.3 **IsValid** Method ***orderedFloatMechMutex*** Usage

***IsValidNoError()*** uses ***orderedFloatMechMutex*** to lock and defer the unlocking of the host ***orderedFloatMechMutex*** object through the ***mu*** parent type member variable.

```go
	df.mu.Lock()

	defer df.mu.Unlock()
```



### 2.4 Private Custom Type: ***lockOpsFloatMechMutex***

This private custom type encapsulates low-level methods designed to lock and unlock pairs of ***orderedFloatMechMutex*** objects.

***IsValid*** methods do not use ***lockOpsFloatMechMutex***.



## 3. ***IsValidNoError()*** Method Design

The following shows an example of a typical ***IsValidNoError()*** method.

```go
// IsValidNoError reports whether the host DecimalFloat object is in
// a valid state.
//
// If the host DecimalFloat object evaluates as 'valid', it is:
//
//   - Properly initialized
//
//   - Contains a valid floating point value
//
//   - Contains a floating point value which is NOT equal to plus
//     or minus infinity.
//
//   - Contains valid values for internal member variables
//     'targetFractionalDigits', 'precision' and rounding 'mode'.
//
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// bool
// Returns 'true' when the host Decimal Float object is in a valid state.
func (df *DecimalFloat) IsValidNoError() bool {

	if df == nil {
		return false
	}

	df.mu.Lock()

	defer df.mu.Unlock()

	isValid, err := new(decimalFloatUtil100).isValidOnErrorDecimalFloat(
		df)

	if err != nil || !isValid {
		return false
	}

	return true
}

```

### Key Design Parameters

1. If the pointer receiver (***df***) is 'nil', ***IsValidNoError()*** always returns a boolean value of ***false***.
2. ***orderedFloatMechMutex*** locks are always engaged before calling the private helper method (***isValidOnErrorDecimalFloat()***).
3. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***.
4. ***IsValidNoError()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: go-***coding-style-custom-types-and-methods***)
5. The called private helper method (***isValidOnErrorDecimalFloat()***) will always return both a boolean value and an error. If the boolean value is ***false***, **OR** if the returned error is non-nil (***error != nil***) , ***IsValidNoError()*** always returns false.   ***IsValidNoError()*** will **ONLY** return a boolean value of ***true*** if the private helper method (***isValidOnErrorDecimalFloat()***) returns both a boolean value of ***true*** **AND** an error equal to nil (***error == nil***).



## 4. ***IsValidOnError()*** Method Design

The following shows an example of a typical ***IsValidOnError()*** method.

```go
// IsValidOnError reports whether the host DecimalFloat object is in
// a valid state. This method differs from method IsValidNoError() in
// that this method returns a boolean value of 'false' plus an error
// identifying the defect which triggered the invalid status.
//
// If the host DecimalFloat object evaluates as 'valid', it is:
//
//   - Properly initialized
//
//   - Contains a valid floating point value
//
//   - Contains a floating point value which is NOT equal to plus
//     or minus infinity.
//
//   - Contains valid values for 'targetFractionalDigits', precision
//     and rounding 'mode'.
//
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// bool
// Returns 'true' when the host Decimal Float object is in a valid state.
//
// error
// If the host Decimal Float object evaluates as 'invalid', an error
// message is returned identifying the underlying defect.
//
// Otherwise, if the host Decimal Float object evaluates as 'valid',
// this return parameter is set to 'nil'.
func (df *DecimalFloat) IsValidOnError() (bool, error) {

	// NewErrorGenericConfig()
	//
	// func (egc *ErrorGenericFactory) NewErrorGenericConfig(
	//    sourceFile string,
	//    parentType string,
	//    thisFunction string) *ErrorGenericFactory
	//
	// Add identification information for this function
	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimalFloat_0001000.go",
		"DecimalFloat",
		"NewFromFloatNumStr()")

	if df == nil {

		// GetErrorInputParameterNilPointer()
		//
		// func (egc *ErrorGenericFactory) GetErrorInputParameterNilPointer(
		//    parameter string,
		//    path string,
		//    fileName string,
		//    url string,
		//    errorContext string,
		//    errorMessage string) error
		//
		// Formats error message and error context for when nil pointers
		// are passed as Function input parameters.
		return false, errGenericCfg.GetErrorInputParameterNilPointer(
			"df == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'd' is a nil pointer")
	}

	df.mu.Lock()

	defer df.mu.Unlock()

	return new(decimalFloatUtil100).isValidOnErrorDecimalFloat(
		df)
}
```

### Key Design Parameters

1. Error Handling is performed according to standard **Error Handling Conventions** as outlined in skill ***go-coding-style-error-handling***.
2. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***.
3. ***IsValidOnError()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: ***go-coding-style-custom-types-and-methods***)
4. If the pointer receiver (***df***) is 'nil', ***IsValidOnError()*** always returns a non 'nil' error.
5. ***orderedFloatMechMutex*** locks are always engaged before calling the private helper method (***isValidOnErrorDecimalFloat()***).
6. The called private helper method (***isValidOnErrorDecimalFloat()***) will always return both a boolean value and an error. Both of these values, the boolean value and the error, are returned by ***IsValidOnError()***.



## 5. ***isValidOnError[Name of Parent Type\]()***

Both public methods ***IsValidNoError()*** and  ***IsValidOnError()*** call a private helper method to perform the actual validation operations. This private helper method is configured on a private custom type located in a lower tier source code file. Typically, ***isValidOnError[Name of Parent Type\]()*** is the only method in this lower tier source code file. This configuration ensures that ***isValidOnError[Name of Parent Type\]()*** will never violate the rule against calling another private method on the same private custom private type in the source code file (Reference Skill ***go-coding-style-custom-types-and-methods*** ) .

The place holder ***[Name of Parent Type\]()*** in the private helper method name ***isValidOnError[Name of Parent Type\]()*** refers to the name of the custom type for which the validation operation will be performed. In the example below ***isValidOnErrorDecimalFloat()*** performs validation on instances of the public custom type ***DecimalFloat***. Public methods ***IsValidNoError()*** and  ***IsValidOnError()***, configured on public custom type ***DecimalFloat***, both call private helper method ***isValidOnErrorDecimalFloat()*** for validation services. 

```go
// Source Code File: decimalFloat_0010000.go

package floatmech

import (
	"fmt"

	ePref "github.com/MikeAustin71/errpref/v2"
)

type decimalFloatUtil100 struct{}

// isValidOnErrorDecimalFloat performs validation tests on a single
// DecimalFloat object passed as input parameter 'decFloat'.
//
// If the DecimalFloat object is invalid, a value of 'false' and an
// error message describing the defect are returned.
//
// If the DecimalFloat object is valid, a values of 'true' and 'nil'
// are returned.
//
// # Input Parameters
//
// decFloat *DecimalFloat
// A pointer to a DecimalFloat object. This object will be subjected
// to testing to determine if it is valid or invalid.
//
// # Return Parameters
//
// bool
// If input parameter 'decFloat' evaluates as a valid DecimalFloat
// object, a boolean value of 'true' is returned. Otherwise, a value
// of false is returned.
//
// error
// If input parameter 'decFloat' evaluates as a valid DecimalFloat
// object, the error return will be set to nil. If 'decFloat' is
// invalid, this returned error object will contain an error message
// describing the defect.
func (decFloatU100 *decimalFloatUtil100) isValidOnErrorDecimalFloat(decFloat *DecimalFloat) (bool, error) {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimalFloat_0010000.go",
		"decimalFloatUtil100",
		"isValidDecimalFloat()")

	if decFloatU100 == nil {

		return false, errGenericCfg.GetErrorInputParameterNilPointer(
			"decFloatU070 == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'decFloatU070' is a nil pointer")

	}

	if decFloat == nil {

		return false, errGenericCfg.GetErrorInputParameterNilPointer(
			"decFloat == nil",
			"",
			"",
			"",
			"'decFloat' is nil",
			"Error: Input parameter 'decFloat' is a nil pointer")
	}

	if decFloat.isValid == false {

		return false, errGenericCfg.GetErrorNativeToFunction(
			"decFloat.isValid == false",
			"", "", "",
			"'decFloat' has NOT been properly initialized.",
			"Error: 'decFloat' DecimalFloat object is uninitialized and invalid")

	}

	if decFloat.val == nil {

		decFloat.isValid = false

		return false, errGenericCfg.GetErrorNativeToFunction(
			"decFloat.val == nil",
			"", "", "",
			"'decFloat.val' is a nil pointer.\n"+
				"This signals the Decimal Float object is uninitialized",
			"Error: 'decFloat' DecimalFloat object is uninitialized and invalid")

	}

	if decFloat.val.IsInf() {

		decFloat.isValid = false

		return false, errGenericCfg.GetErrorNativeToFunction(
			fmt.Sprintf("decFloat.val = %s", decFloat.val.String()),
			"", "", "",
			"'decFloat.val' = Infinity.\n",
			"Error: 'decFloat' has a value of 'Infinity' and is invalid")
	}

	return true, nil
}

```

### Key Design Parameters

1. ***isValidOnError[Name of Parent Type\]()*** validation operations are unique and customed to the design and function of the Parent Type Object on which validation operations will be performed.
2. It quite common for ***isValidOnError[Name of Parent Type\]()*** methods to call other private or public helper methods configured on separate custom types and stored in separate source code file.
3. Error Handling is performed according to standard **Error Handling Conventions** as outlined in skill ***go-coding-style-error-handling***. 
4. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***. 
5. ***isValidOnError[Name of Parent Type\]()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: go-***coding-style-custom-types-and-methods***).
6. If the pointer receiver (***decFloatU070***) is 'nil', ***isValidOnError[Name of Parent Type\]()*** always returns a non 'nil' error.
7. ***orderedFloatMechMutex*** locks are almost never used. ***isValidOnError[Name of Parent Type\]()*** relies on calling public methods to engage ***orderedFloatMechMutex*** locks as needed. 



## 6. Temporary Files, Scratch Files, Custom Test Files or Custom Directory Structures

If temporary files, scratch files or custom test files or custom directory structures are required, load skill  **`go-coding-style-temporary-files`** and follow the directives.



## 7. Error Handling Conventions

All public and private methods follow the project error-handling
conventions defined in skill **`go-coding-style-error-handling`**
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



## **8. Method Calling Constraints**

*   **NO Public-to-Public Calls**: Public Methods configured on a specific Custom Type **MUST NOT** call other Public Methods on that same Custom Type instance. No exceptions.
*   **Separation of Concerns**: Custom Types should generally contain either all Public Methods or all Private Methods. If a Public Method needs a helper, put the Private Method in a separate Custom Type source code file. 



## 9. Method Ordering

Methods in a source code file should be listed **in alphabetical order by method name**.



## 10. After Creating, Modifying or Deleting any Source Code Always Follow These Procedures and Run These Commands

Load skill ***go-coding-test-guidelines*** and reference:

###  ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`** 

### ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run Tests

### 
