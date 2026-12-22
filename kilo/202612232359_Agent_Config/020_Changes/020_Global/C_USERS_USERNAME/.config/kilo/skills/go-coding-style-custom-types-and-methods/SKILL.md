---
name: # go-coding-style-custom-types-and-methods
## Agent Directive
description: Use this skill ONLY when configuring custom types and their methods in the 'Go' programming language. 
---



# go-coding-style-custom-types-and-methods

## Agent Directive

> **MANDATORY**: Writing and/or modifying Go custom types and methods must be conducted in strict accordance with the rules defined in this document. Never bypass these rules.

---



## 1. Custom Types and Methods - Functionality

The structure of methods on custom types is the standard means for providing source code functionality in ***go*** projects. The use of methods on custom types is preferred to standalone functions.



## 2. Concurrency, Parallelism and Thread Safety



### 2-a Architectural Design Goals

The architectural design goals of **Concurrency**, **Parallelism** and **Thread Safety** are addressed through the integration of two private custom types:

- **orderedFloatMechMutex** - Encapsulates a ***sync.Mutex*** object
- **lockOpsFloatMechMutex** - Coordinates low-level locking and unlocking operations for pairs of ***orderedFloatMechMutex*** objects

### 2-b Definition of Terms: Concurrency, Parallelism and Thread Safety

#### 2-b-1 Concurrency

Concurrency in software development is the practice of structuring a program so multiple tasks make progress during overlapping time periods, even on a single CPU, by interleaving their execution.

#### 2-b-2 Parallelism

Parallelism in software development refers to executing multiple tasks simultaneously—typically across multiple CPU cores—to improve performance, speed, and throughput in compute‑intensive or multi-version development workflows.

#### 2-b-3 Thread Safety

**Thread safety** refers to the property of a function, class, method, or data structure that ensures it can be accessed or modified by multiple threads **concurrently without causing incorrect behavior, race conditions, or data corruption**

### 2-c Private Custom Type: ***orderedFloatMechMutex***

Encapsulates a sync.Mutex object and provides a unique ***Identifier (id)*** for each instance of ***orderedFloatMechMutex***. This ***id*** ensures correct processing sequence for mutex locking and unlocking operations.

***orderedFloatMechMutex*** Source Code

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

##### ***orderedFloatMechMutex*** Usage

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

As a general rule, public methods on public custom types should be configured with an ***orderedFloatMechMutex*** object.



### 2-d Private Custom Type: ***lockOpsFloatMechMutex***

This private custom type encapsulates low-level methods designed to lock and unlock pairs of ***orderedFloatMechMutex*** objects.

These locking and unlocking operations on ***sync.Mutex*** objects encapsulated by ***orderedFloatMechMutex*** present challenges in that the order of mutex locking and unlocking can lead to deadlocks. The situation is further complicated by the ***go*** garbage collector which can alter pointer addresses. The risk of deadlocks is mitigated by passing ***orderedFloatMechMutex*** objects to private methods on type ***lockOpsFloatMechMutex*** for purposes of locking and unlocking operations. This combination of passing ***orderedFloatMechMutex*** to ***lockOpsFloatMechMutex*** private methods ensures that lower pointer addresses are locked first and that when unlocking the mutex, lower pointer addresses are unlocked last.

##### ***lockOpsFloatMechMutex*** Source Code

```go
// Source Code File: lockOpsFloatMechMutex_0001000.go

package floatmech

import ePref "github.com/MikeAustin71/errpref/v2"

// lockOpsFloatMechMutex encapsulates methods designed to lock and
// unlock pairs of orderedFloatMechMutex objects.
//
// Type orderedFloatMechMutex is located in source code file
// orderedFloatMechMutex_0001000.go.
type lockOpsFloatMechMutex struct{}

// lockOrderedFloatMechMutexPair acquires two orderedFloatMechMutex instances in
// strictly ascending lockID() order.
func (lockOps *lockOpsFloatMechMutex) lockOrderedFloatMechMutexPair(a *orderedFloatMechMutex, b *orderedFloatMechMutex) error {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"orderedFloatMechMutex_0002000.go",
		"lockOpsFloatMechMutex",
		"lockOrderedFloatMechMutexPair()")

	if lockOps == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"lockOps", "", "", "",
			"Invalid method pointer receiver",
			"Error: Pointer receiver 'lockOps' is 'nil'")
	}

	if a == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"a", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'a' is a nil pointer")
	}

	if b == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"b", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'b' is a nil pointer")
	}

	if a == b {

		a.Lock()

		return nil
	}

	if a.lockID() < b.lockID() {

		a.Lock()

		b.Lock()

		return nil
	}

	b.Lock()

	a.Lock()

	return nil
}

// unlockOrderedFloatMechMutexPair releases two orderedFloatMechMutex instances in
// the exact reverse order in which lockOrderedFloatMechMutexPair acquired
// them.
func (lockOps *lockOpsFloatMechMutex) unlockOrderedFloatMechMutexPair(
	a *orderedFloatMechMutex, b *orderedFloatMechMutex) error {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"orderedFloatMechMutex_0002000.go",
		"lockOpsFloatMechMutex",
		"unlockOrderedFloatMechMutexPair()")

	if lockOps == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"lockOps", "", "", "",
			"Invalid method pointer receiver",
			"Error: Pointer receiver 'lockOps' is 'nil'")
	}

	if a == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"a", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'a' is a nil pointer")
	}

	if b == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"b", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'b' is a nil pointer")
	}

	if a == b {

		a.Unlock()

		return nil
	}

	if a.lockID() < b.lockID() {

		b.Unlock()

		a.Unlock()

		return nil
	}

	a.Unlock()

	b.Unlock()

	return nil
}
```



## 3. Public Methods on Custom Types

Public methods on custom types are typically designed as public entry points to calculations, procedures and operations. This structure is preferred over global public standalone functions.

### Key Points:

1. Public methods on custom types are always created and inserted into the source file, under the custom type, **by method name in, alphabetical order**.

2. As a general rule, public methods on custom types should always be configured with ***orderedFloatMechMutex*** objects when those methods modify or read the custom type's internal structure data elements, or when those methods pass internal structure data elements to helper methods.

3. Public methods on custom types **always use Pointer Receivers**.

4. Because all public methods use Pointer Receivers, all public methods must include ***nil*** guards to avoid ***panic*** errors.

   ```go
   func (LCDcalc *LCDCalculation) CalculateLCD(a, b int) (int, error) {
    	
       // NewErrorGenericConfig()
       //
       // func (egc *ErrorGenericFactory) NewErrorGenericConfig(
       //    sourceFile string,
       //    parentType string,
       //    thisFunction string) *ErrorGenericFactory
       //
     	// Add identification information for this function
       errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
   		"CalculateLCD_0010.go",
   		"",
   		"CalculateLCD()")
   
       if LCDcalc == nil {
         	// Handle Nil Pointer Receiver
           err:= errGenericCfg.GetErrorInputParameterNilPointer(
                   "value1", "", "", "",
                   "Invalid method input parameter",
                   "Error: Input parameter 'value1' is a nil pointer")
     
           return -1, err
       }
   	
   	...
   ```

   

5. Public methods on custom types are configured as public entry points to calculations, procedures and operations. As such they perform initial input parameter validation and call internal private methods on custom private types located in a separate source code files to perform the actual calculation, procedure or operation. 

6. Public methods on custom types are treated as ***top level*** methods and located in a source code file with a **_0001000** file number component.

   Example:

   ```bash
   # Public entry point to lowest common denominator caclulation is located in source code file: LowestCommonDenom_0001000.go. 
   
   # The mechanics of the lowest common denominator calculation are configured in a private method on
   # a custom type located in source code file: LowestCommonDenom_0002000.go.
   
   ```

   

### Example Public Methods on Public Custom Type:

```go
package floatmech

import (
	"errors"
	"fmt"
	"math/big"
	"math/bits"

	ePref "github.com/MikeAustin71/errpref/v2"
)

const (
	// maxSciExp caps the absolute value of a scientific notation exponent (e.g., 1e10000)
	// to prevent big.Rat.SetString from allocating huge buffers.
	maxSciExp = 10000

	// maxFracDigits caps requested fractional digits to prevent int(reqFracDigits)
	// overflow and excessive memory allocation.
	maxFracDigits = 1_000_000
)

type DecimalFloat struct {
	mu                     orderedFloatMechMutex // Encapsulates sync.Mutex
	val                    *big.Float
	isValid                bool
	targetFractionalDigits uint
	prec                   uint
	mode                   big.RoundingMode
}

// CloneNoError returns a newly created *DecimalFloat object which is
// an exact clone of the host DecimalFloat object. This method
// differs from method CloneOnError() in that this method does not
// return an error.
//
// If errors are encountered, this method returns an invalid clone. A
// cloned instance of Decimal Float in an invalid state will return
// 'false' when evaluated by methods IsValidNoError() and
// IsValidOnError().
//
// The clone's 'val' is a deep copy of the host's 'big.Float',
// created under the host's mutex so concurrent readers and writers
// of the host never observe a partially-copied value. The returned
// clone is a brand-new object owned exclusively by the caller and is
// not locked.
//
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// *DecimalFloat
// Pointer to a newly created DecimalFloat object containing
// duplicate member variable values to those in the host DecimalFloat
// object.
//
// Note: If errors were encountered during processing, this
// DecimalFloat object will be returned in an invalid state.
func (df *DecimalFloat) CloneNoError() *DecimalFloat {

	invalidDecFloat := &DecimalFloat{}

	err := new(decimalFloatUtil080).setInvalidDecFloat(invalidDecFloat)

	if err != nil {
		return &DecimalFloat{}
	}

	if df == nil {
		return invalidDecFloat
	}

	df.mu.Lock()

	defer df.mu.Unlock()

	cloned := new(DecimalFloat)

	err = new(decimalFloatUtil060).cloneInto(df, cloned)

	if err != nil {
		return invalidDecFloat
	}

	return cloned
}

// CloneOnError returns a newly created *DecimalFloat object which is an
// exact clone of the host DecimalFloat object.
//
// The clone's 'val' is a deep copy of the host's 'big.Float',
// created under the host's mutex so concurrent readers and
// writers of the host never observe a partially-copied value.
// The returned clone is a brand-new object owned exclusively by
// the caller and is not locked.
//
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// *DecimalFloat
// Pointer to a newly created DecimalFloat object containing
// duplicate member variable values to those in the host
// DecimalFloat object.
//
// error
// If errors are encountered during the cloning process, this
// returned error object contains an appropriate error message.
// Otherwise, this return parameter is set to 'nil'.
func (df *DecimalFloat) CloneOnError() (*DecimalFloat, error) {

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
		"CloneOnError()")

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
		return &DecimalFloat{}, errGenericCfg.GetErrorInputParameterNilPointer(
			"df == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'df' is a nil pointer")
	}

	df.mu.Lock() // Lock orderedFloatMechMutex object

	defer df.mu.Unlock() // Defer unlocking orderedFloatMechMutex object

	cloned := new(DecimalFloat)

	err := new(decimalFloatUtil060).cloneInto(df, cloned)

	if err != nil {

		// GetErrorFromFunctionCall()
		//
		// func (egc *ErrorGenericFactory) GetErrorFromFunctionCall(
		//    calledFunctionType string,
		//    calledFunction string,
		//    errorContext string,
		//    errorMessage string,
		//    returnedCalledFunctionError error) error
		//
		// Adds error context to errors returned by other
		// Functions.
		return new(DecimalFloat), errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil060",
			"cloneInto(df, cloned)",
			"Copy df (a.k.a. 'source) -> cloned (a.k.a. 'destination')",
			"Copy operation failed",
			err)
	}

	return cloned, nil
}

// CopyIn receives an incoming 'DecimalFloat' object (copySource)
// and copies those structure member variable values into the
// structure member variables of the host, or receiving,
// 'DecimalFloat' object.
//
// # Input Parameters
//
// copySource *DecimalFloat
// Member variable values from this DecimalFloat object will
// be copied into the corresponding member variables of the
// host, or receiving, DecimalFloat object.
//
// # Return Parameters
//
// err error
// If this method completes successfully, this error parameter is set
// to 'nil'. Otherwise, it is configured with an appropriate error
// message.
func (df *DecimalFloat) CopyIn(copySource *DecimalFloat) (err error) {

	err = nil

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
		"CopyIn()")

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
		return errGenericCfg.GetErrorInputParameterNilPointer(
			"df == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'df' is a nil pointer")
	}

	if copySource == nil {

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
		return errGenericCfg.GetErrorInputParameterNilPointer(
			"copySource == nil",
			"",
			"",
			"",
			"copySource is a nil pointer",
			"Error: Input parameter 'copySource' is a nil pointer")
	}

	// Host Decimal Float Object and 'copyDestination' object are
	// the same object.
	if copySource == df {
		// err = nil
		return err
	}

	lockFuncPtr := new(decimalFloatUtil070)

	// Lock both Host and 'copySource' orderedFloatMechMutex
	// objects in proper sequence.
	err2 := lockFuncPtr.lockPairDecimalFloatTypes(df, copySource)

	if err2 != nil {

		err = errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil100",
			"lockPairDecimalFloatTypes((df, copySource)",
			"",
			"'lock' operation failed",
			err2)

		return err
	}

	var unlockErr error

	defer func() {

		// Defer unlocking of both Host and 'copySource'
		// orderedFloatMechMutex objects. The object pair
		// will be unlocked in proper sequence on exit.
		unlockErr = lockFuncPtr.unlockPairDecimalFloatTypes(df, copySource)

		err = errors.Join(err, unlockErr)

	}()

	// Perform the copy operation. 'copySource' will be
	// validated by 'cloneInto()'.
	err2 = new(decimalFloatUtil060).cloneInto(copySource, df)

	if err2 != nil {

		// GetErrorFromFunctionCall()
		//
		// func (egc *ErrorGenericFactory) GetErrorFromFunctionCall(
		//    calledFunctionType string,
		//    calledFunction string,
		//    errorContext string,
		//    errorMessage string,
		//    returnedCalledFunctionError error) error
		//
		// Adds error context to errors returned by other
		// Functions.
		err = errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil060",
			"cloneInto(copySource, df)",
			"Copy copySource -> df (a.k.a. Copy Destination)",
			"Copy operation failed",
			err2)
	}

	return err
}

// CopyOut receives an outgoing 'DecimalFloat' object (copyDestination)
// and copies the host Decimal structure member variable values into
// the structure member variables of this copyDestination 'DecimalFloat'
// object.
//
// # Input Parameters
//
// copyDestination *DecimalFloat
// Member variable values from the host (source) DecimalFloat
// object will be copied into corresponding member variables
// of the copyDestination DecimalFloat object.
//
// # Return Parameters
//
// err error
// If this method completes successfully, this error parameter is set
// to 'nil'. Otherwise, it is configured with an appropriate error
// message.
func (df *DecimalFloat) CopyOut(copyDestination *DecimalFloat) (err error) {

	err = nil

	// NewErrorGenericConfig()
	//
	// func (egc *ErrorGenericFactory) NewErrorGenericConfig(
	//    sourceFile string,
	//    parentType string,
	//    thisFunction string) *ErrorGenericFactory
	//
	// Add identification information for this function
	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimal_0001000.go",
		"DecimalFloat",
		"CopyOut()")

	if df == nil {

		// func (egc *ErrorGenericFactory) GetErrorInputParameterNilPointer(
		//    parameter string,
		//    path string,
		//    fileName string,
		//    url string,
		//    errorContext string,
		//    errorMessage string) error
		//
		// Formats error message and error context for nil pointers
		// passed as Function input parameters.
		return errGenericCfg.GetErrorInputParameterNilPointer(
			"df == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'df' is a nil pointer")

	}

	if copyDestination == nil {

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
		return errGenericCfg.GetErrorInputParameterNilPointer(
			"copyDestination == nil",
			"",
			"",
			"",
			"copyDestination is a nil pointer",
			"Error: Input parameter 'copyDestination' is a nil pointer")
	}

	// Host Decimal Float Object and 'copyDestination' object are
	// the same object.
	if copyDestination == df {
		// err = nil
		return err
	}

	lockFuncPtr := new(decimalFloatUtil070)

	// Lock both Host and 'copySource' orderedFloatMechMutex
	// objects in proper sequence.
	err2 := lockFuncPtr.lockPairDecimalFloatTypes(df, copyDestination)

	if err2 != nil {

		err = errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil100",
			"lockPairDecimalFloatTypes((df, copySource)",
			"",
			"'lock' operation failed",
			err2)

		return err
	}

	var unlockErr error

	defer func() {

		// Defer unlocking of both Host and 'copyDestination'
		// orderedFloatMechMutex objects. The object pair
		// will be unlocked in proper sequence on exit.
		unlockErr = lockFuncPtr.unlockPairDecimalFloatTypes(df, copyDestination)

		err = errors.Join(err, unlockErr)

	}()

	// Perform the copy operation. 'df' (copy source) will
	// be validated by 'cloneInto()'.
	err2 = new(decimalFloatUtil060).cloneInto(df, copyDestination)

	if err2 != nil {

		// GetErrorFromFunctionCall()
		//
		// func (egc *ErrorGenericFactory) GetErrorFromFunctionCall(
		//    calledFunctionType string,
		//    calledFunction string,
		//    errorContext string,
		//    errorMessage string,
		//    returnedCalledFunctionError error) error
		//
		// Adds error context to errors returned by other
		// Functions.
		err = errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil060",
			"cloneInto(df, copyDestination)",
			"Copy df (a.k.a. 'source) -> copyDestination",
			"Copy operation failed",
			err2)
	}

	return err
}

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



##  4. Private Methods on Custom Types

Private methods on custom types are typically designed as private entry points to source code which actually performs calculations, procedures and operations. This structure is preferred over global private standalone functions.

### Key Points

1. Private methods on custom types are always created and inserted into the source file, under the custom type, **by method name in, alphabetical order**.

2. Private methods on custom types are typically **not** configured with mutex objects.

3. Private methods on custom types always use Pointer Receivers.

4. Because all private methods use Pointer Receivers, all private methods must include ***nil*** guards to avoid ***panic*** errors.

   ```go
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

   

5. Private methods on custom types do the actual heavy lifting for calculations, procedures and operations. The internal mechanics of calculations, procedures and operations are typically performed by private methods on custom types. 

6. Public methods on custom types typically call private methods on custom types.

7. When private methods on custom types need to call helper methods, they generally call other, lower level, private methods on private custom types. 

8. Private methods on custom types are treated as ***lower level*** methods. The first level of private methods on custom types is typically located in a source code file with a file number component beginning with **_0002000**. 

9. As private methods on custom types are added in logical groups, they are generally located in lower tier levels with numbering components like **_0003000**, **_0004000**, **_0005000** , etc.

10. Private methods grouped together in lower level files (**_0003000**, **_0004000**, **_0005000** etc.) are generally encapsulated in private custom types.

### Example Private Method on Custom Type:

Notice the name of the private custom type is styled as **`lowComDenomUtil020`**. If the name for a new private custom type is not obvious, name after the top level type with suffix ***Util*** and the file number: ***lcdCalcUtil020***.

```go
// Source Code File: decimalFloat_0009000.go

package floatmech

import (
	"math/big"

	ePref "github.com/MikeAustin71/errpref/v2"
)

type decimalFloatUtil090 struct{}

// setValidZeroDecFloat receives an instance of DecimalFloat and
// proceeds to configure that object with a value of zero and
// returns the object qualifying as a valid Decimal Float object.
//
// This method therefore sets input parameter 'decFloat' to a value
// of zero with 256-bits of precision. 'mode' is set to
// 'big.ToNearestEven'.
//
// When returned, 'decFloat' is configured as a valid DecimalFloat
// object.
//
// # Input parameters
//
// decFloat *DecimalFloat
// A pointer to a *DecimalFloat object. If this  input parameter is
// a 'nil' pointer, an error is returned.
//
// # Return Parameters
//
// error
// If errors are encountered during processing an appropriate error
// message is returned. Otherwise, this return parameter is set to
// 'nil' signaling there were no errors identified.
func (decFloatU090 *decimalFloatUtil090) setValidZeroDecFloat(decFloat *DecimalFloat) error {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimal_0009000.go",
		"decimalFloatUtil090",
		"setValidZeroDecFloat()")

	if decFloatU090 == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"decFloatU090 == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'decFloatU090' is a nil pointer")
	}

	if decFloat == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"decFloat == nil",
			"",
			"",
			"",
			"'decFloat' is nil",
			"Error: Input parameter 'decFloat' is a nil pointer")
	}

	decFloat.mode = big.ToNearestEven

	decFloat.val = new(big.Float).SetMode(big.ToNearestEven).SetPrec(256)

	decFloat.isValid = true

	return nil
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



## **6. Method Calling Constraints**

*   **NO Public-to-Public Calls**: Public Methods configured on a specific Custom Type **MUST NOT** call other Public Methods on that same Custom Type instance. No exceptions.
*   **Separation of Concerns**: Custom Types should generally contain either all Public Methods or all Private Methods. If a Public Method needs a helper, put the Private Method in a separate Custom Type source code file. 



## 7. Method Ordering

Methods in a source code file should be listed **in alphabetical order by method name**.



## 8. Temporary Files, Scratch Files, Custom Test Files or Custom Directory Structures

If temporary files, scratch files or custom test files or custom directory structures are required, load skill  **`go-coding-style-temporary-files`** and follow the directives.



## 9. After Creating, Modifying or Deleting any Source Code Always Follow These Procedures and Run These Commands

Load skill ***go-coding-test-guidelines*** and reference:

###  ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`** 

### ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run Tests

