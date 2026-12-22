---
name: go-copy-methods
description: Use this skill ONLY when configuring copy and clone methods on custom types. 
---



# Copy Methods: CopyIn(), CopyOut(), CloneNoError() and CloneOnError() Method Configuration Guidelines

## Agent Directive
> **MANDATORY**: When public methods are configured on custom types with sync.Mutex protection, those custom types will require four separate public methods to perform copy operations. Those separate public methods will be named ***CloneNoError()*** , ***CloneOnError()***, ***CopyIn()***, and ***CopyOut()***.  The actual copy operation will be carried out by a private helper method named ***cloneInto()*** located in a lower-tier source code file.
>
> > For all Copy methods: <u>Never</u> copy pointers to pointers. Always create a new object with equal values and set the receiving pointer to that new object.
> >
> > ```go
> > // Always Create a New Object
> > df.val = new(big.Float).SetPrec(copySource.val.Prec()).SetMode(copySource.val.Mode()).Set(copySource.val)
> > ```
>
> Never bypass these rules.



## 1. Background

### 1-a Copy Methods Are Required

When public methods are configured on custom types, and are additionally configured orderedFloatMechMutex which encapsulates a sync.Mutex object. As such, these custom types cannot be copied using a simple copy operation. 

#### Example Public Custom Type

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


// SetTargetFractionalDigits sets the internal DecimalFloat member
// variable 'targetFractionalDigits'. This 'uint' value is used to 
// control the number of fractional digits to the right of the
// decimal point maintained by the DecimalFloat floating point
// numerical value.
//
// Input Parameters
// ----------------
//
// targetFractionalDigits uint 
// The number of fractional digits of accuracy that will be
// maintained an output on demand by the host DecimalFloat
// object.
//
// error
// If no processing errors are encountered, this return parameter
// will be set to nil.
func (df *DecimalFloat) SetTargetFractionalDigits(targetFractionalDigits uint) error {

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
		"SetTargetFractionalDigits()")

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
			"Error: Pointer Receiver 'd' is a nil pointer")
	}


	df.mu.Lock() // <-- // orderedFloatMechMutex encapsulates sync.Mutex object

	defer df.mu.Unlock() // <-- orderedFloatMechMutex encapsulates sync.Mutex object

	if targetFractionalDigits > maxFracDigits {

		return errGenericCfg.GetErrorNativeToFunction(
				fmt.Sprintf("targetFractionalDigits= %v", targetFractionalDigits),
				"",
				"",
				"",
				"Input parameter 'targetFractionalDigits' exceeds maximum allowed value.",
				fmt.Sprintf("ERROR: targetFractionalDigits (%d) exceeds maximum allowed (%d)",
					targetFractionalDigits, maxFracDigits))
	}

	df.targetFractionalDigits = targetFractionalDigits
	
	return nil
}
```

 In this custom type configuration, with ***sync.Mutex*** objects , the solution needed to perform copy operations is provided by four separate public methods: ***CloneNoError()*** , ***CloneOnError()***, **CopyIn()** and ***CopyOut()***. Note that ***CloneNoError()*** is the only one of these four methods that does **not** use locking ***sync.Mutex*** objects.



### 1-b Concurrency, Parallelism and Thread Safety

#### 1-b-1 Architectural Design Goals

The architectural design goals of **Concurrency**, **Parallelism** and **Thread Safety** are addressed through the integration of two private custom types:

- **orderedFloatMechMutex** - Encapsulates a ***sync.Mutex*** object
- **lockOpsFloatMechMutex** - Coordinates low-level locking and unlocking operations for pairs of ***orderedFloatMechMutex*** objects

#### 1-b-2 Definition of Terms: Concurrency, Parallelism and Thread Safety

##### Concurrency

Concurrency in software development is the practice of structuring a program so multiple tasks make progress during overlapping time periods, even on a single CPU, by interleaving their execution.

##### 1-b-2.1 Parallelism

Parallelism in software development refers to executing multiple tasks simultaneously—typically across multiple CPU cores—to improve performance, speed, and throughput in compute‑intensive or multi-version development workflows.

##### 1-b-2.2 Thread Safety

**Thread safety** refers to the property of a function, class, method, or data structure that ensures it can be accessed or modified by multiple threads **concurrently without causing incorrect behavior, race conditions, or data corruption**

### 1-c Private Custom Type: ***orderedFloatMechMutex***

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



### 1-d Private Custom Type: ***lockOpsFloatMechMutex***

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



## 2. The Copy Operations Workhorse - ***cloneInto()***

All of the public copy operations call a single private helper method configured on a private custom type located in a lower tier source code file. This method is named, ***cloneInto()***.

An example of ***cloneInto()*** is shown below:

```go
package floatmech

import (
	"math/big"

	ePref "github.com/MikeAustin71/errpref/v2"
)

type decimalFloatUtil060 struct{}

// cloneInto deep-copies the validated member variable values of
// the source DecimalFloat object into the destination DecimalFloat
// object.
//
// The source object is re-validated before the copy proceeds.  The
// slice members 'intDigitsAbsValueRunes' and
// 'thousandsSeparatorRunes' are copied element-by-element and the
// pointer members 'numType' and 'numericSign' are copied via their
// respective CopyIn() methods, so the destination object never shares
// memory with the source object.
//
// The method is nil receiver tolerant: calling it on a nil pointer
// receiver returns an error instead of panicking.
//
// Input Parameters
// ----------------
//
// source *DecimalFloat
// Pointer to the DecimalFloat object whose member variable
// values are copied into the destination object.  This
// parameter must be a non-nil pointer to a valid
// DecimalFloat object.
//
// dest *DecimalFloat
// Pointer to the destination DecimalFloat object receiving
// the source object's member variable values.  This
// parameter must be a non-nil pointer.
//
// Return Parameters
// -----------------
//
// error
// Returns 'nil' on success.  Returns a non-nil error if the
// pointer receiver is nil, if either input object is a nil
// pointer, if the source object fails validation, or if any
// copy operation fails.
func (decFloatU060 *decimalFloatUtil060) cloneInto(source *DecimalFloat, dest *DecimalFloat) error {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimal_0006000.go",
		"decimalFloatUtil060",
		"isValidDecimalFloat()")

	if decFloatU060 == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"decFloatU060 == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'decFloatU060' is a nil pointer")

	}

	if source == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"source *DecimalFloat",
			"",
			"",
			"",
			"'source' is nil",
			"Error: Input parameter 'source' is a nil pointer")
	}

	if dest == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"dest *DecimalFloat",
			"",
			"",
			"",
			"'dest' is nil",
			"Error: Input parameter 'dest' is a nil pointer")
	}

	// cloneInto() ALWAYS validates the source object
	isValid, err := new(decimalFloatUtil100).isValidOnErrorDecimalFloat(source)

	if !isValid || err != nil {

		return errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil070",
			"isValidOnErrorDecimalFloat(source)",
			"Input parameter 'source' *DecimalFloat failed validation tests",
			"'source' is invalid",
			err)
	}

	dest.val = new(big.Float).SetPrec(source.val.Prec()).SetMode(source.val.Mode()).Set(source.val)

	dest.targetFractionalDigits = source.targetFractionalDigits

	dest.prec = source.prec

	dest.mode = source.mode

	dest.isValid = source.isValid

	return nil
}

```

This particular example of ***cloneInto()*** is located in source code file **`decimalFloat_0006000.go`**, a lower tier source code file. By isolating ***cloneInto()*** as the single method in this source code file, ***cloneInto()*** now has the flexibility to call other helper methods as needed. Other methods could be housed in **`decimalFloat_0006000.go`**, but all methods in that file must not violate the rule against calling helper methods on the same custom type. Such helper methods may only call other helper methods on other types. 



## 3. ***CloneNoError()***

***CloneNoError()*** is the first of the public facing method copy method.  It is distinguished by the fact that it does NOT return an error. If errors are encountered, an invalid type is returned instead, This invalid type can later be evaluated and classified by calling ***IsValid()*** methods.

### Key Points

1. The ***CloneNoError()*** method is unique in that is does not require, and does not use. locking ***orderedFloatMechMutex*** objects. 
2. The ***CloneNoError()*** method does not return an ***error*** object. If errors are identified, ***CloneNoError()*** returns an invalid version of the cloned object.
3. ***CloneNoError()*** methods should be configured as shown in the example below:

```go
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
```



## 4. CloneOnError()

### Key Points

1. ***CloneOnError()*** methods require locking ***orderedFloatMechMutex*** objects.
2. ***CloneOnError()*** methods should be configured as shown in the example below:

```go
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

	defer df.mu.Unlock() // Defer unlocking of orderedFloatMechMutex object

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

```



## 5. ***CopyIn()***

***CopyIn()*** is one of the four public facing copy methods.

### Key Points

1. **CopyIn()** methods are always configured with pairs of locking ***orderedFloatMechMutex*** objects.
2. ***CopyIn()*** methods always lock the ***orderedFloatMechMutex*** object on the host object.
3. **CopyIn()** methods always lock the ***orderedFloatMechMutex*** object on the incoming ***copySource*** object as shown in the following example. 
4. **CopyIn()** methods should be configured as shown in the example below:

```go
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

```



## 6. ***CopyOut()***

***CopyOut()*** is another of the four public facing copy methods.

### Key Points

1. **CopyOut()** methods require locking ***orderedFloatMechMutex*** objects.
2. **CopyOut** methods always lock the ***orderedFloatMechMutex*** object on the host or source object.
3. **CopyOut()** methods always lock the ***orderedFloatMechMutex*** object on the outgoing ***copyDestination*** object as shown in the following example. 
4. **CopyOut()** methods should be configured as shown in the example below:

```go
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
		return err}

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
```



## 7. ***CopyIn()*** and ***CopyOut*** Depend On Locking/Unlocking Pairs of ***orderedFloatMechMutex*** in Proper Sequence

Public methods ***CopyIn()*** and ***CopyOut*** lock and unlock pairs of ***orderedFloatMechMutex*** objects for incoming and host objects of the same type. These locking and unlocking operations on the encapsulated ***sync.Mutex*** object present challenges in that the order of mutex locking and unlocking can lead to deadlocks. This situation is further complicated by the ***go*** Garbage Collector which can alter the values of pointer addresses. ***orderedFloatMechMutex*** objects (Section 1-c above) processed by ***lockOpsFloatMechMutex*** methods (Section 1-d above) eliminate these pointer address sequencing risks. Calling private methods on type ***lockOpsFloatMechMutex***, and passing ***orderedFloatMechMutex*** objects is therefore essential to eliminate potential deadlock conditions. 

To ensure error free mutex locking and unlocking operations, all  public ***CopyIn()*** and ***CopyOut()*** methods must call into private helper methods designed to process their specific parent types (***DecimalFloat*** in this example).

The private helper methods ***lockPairDecimalFloatTypes()*** and ***unlockPairDecimalFloatTypes()*** call low level private methods on the ***lockOpsFloatMechMutex*** type to perform error free locking and unlocking operations on ***orderedFloatMechMutex*** objects.

The private helper methods ***lockPairDecimalFloatTypes()*** and ***unlockPairDecimalFloatTypes()*** must always be configured on a private custom type accessible by the public parent type (***DecimalFloat*** in this example) and must always be structured as shown in the sample code below:

```go
// Source Code File:decimalFloat_0007000.go"

package floatmech

import ePref "github.com/MikeAustin71/errpref/v2"

type decimalFloatUtil070 struct{}

func (decFloatU070 *decimalFloatUtil070) lockPairDecimalFloatTypes(
	a *DecimalFloat, b *DecimalFloat) error {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimalFloat_0007000.go",
		"decimalFloatUtil070",
		"lockPairDecimalFloatTypes()")

	if decFloatU070 == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"decFloatU070", "", "", "",
			"Invalid method pointer receiver",
			"Error: Pointer receiver 'decFloatU100' is 'nil'")
	}

	if a == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"a", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'a' (*DecimalFloat) is a nil pointer")
	}

	if b == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"b", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'b' (*DecimalFloat) is a nil pointer")
	}

	err := new(lockOpsFloatMechMutex).lockOrderedFloatMechMutexPair(&a.mu, &b.mu)

	if err != nil {

		return errGenericCfg.GetErrorFromFunctionCall(
			"lockOpsFloatMechMutex",
			"lockOrderedFloatMechMutexPair(&a.mu, &b.mu)",
			"",
			"",
			err)

	}

	return nil
}

// unlockPairNumericSignTypes releases the mutexes acquired by the
// decimalFloatUtil070.lockPairDecimalFloatTypes() helper.  Because
// Go's sync.Mutex is a LIFO stack for deferred unlocks, this
// function is called via defer from the methods that acquire the
// locks, guaranteeing both mutexes are released in the reverse order
// of acquisition.
//
// This helper must only be called after a successful call to
// decimalFloatUtil070.lockPairDecimalFloatTypes() with the same two
// object pointers.
//
// # Input Parameters
//
// a *DecimalFloat
// Pointer to an instance of Decimal Float. The orderedFloatMechMutex
// object, a.mu, will be unlocked in the proper sequence with b.mu.
//
// b *DecimalFloat
// Pointer to an instance of Decimal Float. The orderedFloatMechMutex
// object, b.mu, will be unlocked in the proper sequence with a.mu.
//
// # Return Parameters
//
// error
// Set to 'nil' if the method completes successfully and no error
// conditions are encountered. Otherwise, this parameter returns
// an 'error' object encapsulating an appropriate error message.
func (decFloatU070 *decimalFloatUtil070) unlockPairDecimalFloatTypes(
	a *DecimalFloat, b *DecimalFloat) error {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimalFloat_0007000.go",
		"decFloatU070",
		"unlockPairDecimalFloatTypes()")

	if decFloatU070 == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"decFloatU100", "", "", "",
			"Invalid method pointer receiver",
			"Error: Pointer receiver 'decFloatU100' is 'nil'")
	}

	if a == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"a", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'a' (*DecimalFloat) is a nil pointer")
	}

	if b == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"b", "", "", "",
			"Invalid method input parameter",
			"Error: Input parameter 'b' (*DecimalFloat) is a nil pointer")
	}

	err := new(lockOpsFloatMechMutex).unlockOrderedFloatMechMutexPair(&a.mu, &b.mu)

	if err != nil {

		return errGenericCfg.GetErrorFromFunctionCall(
			"lockOpsFloatMechMutex",
			"unlockOrderedFloatMechMutexPair(&a.mu, &b.mu)",
			"",
			"",
			err)

	}

	return nil
}

```



## 8. Temporary Files, Scratch Files, Custom Test Files or Custom Directory Structures

If temporary files, scratch files or custom test files or custom directory structures are required, load skill  **`go-coding-style-temporary-files`** and follow the directives.



## 9. Error Handling Conventions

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



## **10. Method Calling Constraints**

*   **NO Public-to-Public Calls**: Public Methods configured on a specific Custom Type **MUST NOT** call other Public Methods on that same Custom Type instance. No exceptions.
*   **Separation of Concerns**: Custom Types should generally contain either all Public Methods or all Private Methods. If a Public Method needs a helper, put the Private Method in a separate Custom Type source code file. 



## 11. Method Ordering

Methods in a source code file should be listed **in alphabetical order by method name**.



## 12. After Creating, Modifying or Deleting any Source Code Always Follow These Procedures and Run These Commands

Load skill ***go-coding-test-guidelines*** and reference:

###  ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`** 

### ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run Tests

