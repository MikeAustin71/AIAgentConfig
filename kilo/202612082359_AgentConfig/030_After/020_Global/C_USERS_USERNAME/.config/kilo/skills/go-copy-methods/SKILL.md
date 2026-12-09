---
name: go-copy-methods
description: Use this skill ONLY when configuring copy and clone methods on custom types. 
---



# Golang CopyIn(), CopyOut() and Clone() Method Configuration Guidelines

## Agent Directive
> **MANDATORY**: When public methods are configured on custom types with sync.Mutex protection, those custom types will require three separate methods to perform copy operations. Those separate methods will be named CopyIn, CopyOut, and Clone. Never bypass these rules.



## Background - Copy Methods Are Required

When public methods are configured on custom types, and are additionally configured sync.Mutex objects, they cannot be copied using a simple copy operation. 

```go
// Example: Custom Type configured with a sync.Mutex
type DecimalFloat struct {
	mu                     sync.Mutex
	val                    *big.Float
	targetFractionalDigits uint
	prec                   uint
	mode                   big.RoundingMode
}

...

func (df *DecimalFloat) TargetFractionalDigits() uint {

	if df == nil {
		return 0
	}

	df.mu.Lock()

	defer df.mu.Unlock()

	return df.targetFractionalDigits
}
```

 In this custom type configuration, with ***sync.Mutex*** objects , the solution needed to perform copy operations is provided by three separate public methods: **CopyIn()**, ***CopyOut()*** and ***Clone()***.

## CopyIn()

> **NOTE TO AGENT - MANDATORY**: 
> For the CopyIn() method: <u>Never</u> copy pointers to pointers. Always create a new object with equal values and set the receiving pointer to that new object.
>
> ```go
> df.val = new(big.Float).SetPrec(copySource.val.Prec()).SetMode(copySource.val.Mode()).Set(copySource.val)
> ```
>



### Key Points

1. **CopyIn()** methods are always configured with locking ***sync.Mutex*** objects.
2. **CopyIn()** methods always lock the ***sync.Mutex*** object on the incoming ***copySource*** object as shown in the following example. 
3. **CopyIn()** methods should be configured as shown in the example below:

```go

// CopyIn receives an incoming 'DecimalFloat' object (copySource)
// and copies those structure member variable values into the
// structure member variables of the host, or receiving,
// 'DecimalFloat' object.
//
// Input Parameters
// ----------------
//
// copySource *DecimalFloat
// 'Member variable values from this DecimalFloat object will
// be copied into the corresponding member variables of the
// host, or receiving, DecimalFloat object.'
//
// Return Parameters
// -----------------
//
// error
func (df *DecimalFloat) CopyIn(copySource *DecimalFloat) error {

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

	df.mu.Lock()

	defer df.mu.Unlock()

	if copySource == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"copySource == nil",
			"",
			"",
			"",
			"copySource is a nil pointer",
			"Error: Input parameter 'copySource' is a nil pointer")
	}

	if copySource == df {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"copySource == df",
			"",
			"",
			"",
			"Self-copy is not permitted",
			"Error: 'copySource' and host 'df' are the same pointer; self-copy would deadlock")
	}

	copySource.mu.Lock()

	if copySource.val == nil {

		copySource.mu.Unlock()

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"copySource.val == nil",
			"",
			"",
			"",
			"copySource member variable 'val' is a nil pointer",
			"Error: Input parameter 'copySource' member variable 'val' is a nil pointer")
	}

	srcVal := new(big.Float).SetPrec(copySource.prec).SetMode(copySource.val.Mode()).Set(copySource.val)

	srcFracDigits := copySource.targetFractionalDigits

	srcPrec := copySource.prec

	srcMode := copySource.mode

	copySource.mu.Unlock()

	df.val = srcVal

	df.targetFractionalDigits = srcFracDigits

	df.prec = srcPrec

	df.mode = srcMode

	return nil
}

```



## CopyOut()

> **NOTE TO AGENT - MANDATORY**: 
> For the CopyOut() method: <u>Never</u> copy pointers to pointers. Always create a new object with equal values and set the receiving pointer to that new object. 
>
> ```go
> copyDestination.val = new(big.Float).SetMode(d.val.Mode()).Set(d.val)
> ```

### Key Points

1. **CopyOut()** methods require locking ***sync.Mutex*** objects.
2. **CopyOut()** methods always lock the ***sync.Mutex*** object on the outgoing ***copyDestination*** object as shown in the following example. 
3. **CopyOut()** methods should be configured as shown in the example below:

```go

// CopyOut receives an outgoing 'DecimalFloat' object (copyDestination)
// and copies the host Decimal structure member variable values into
// the structure member variables of this copyDestination 'DecimalFloat'
// object.
//
// Input Parameters
// ----------------
//
//	copyDestination *DecimalFloat
//	  Member variable values from the host (source) DecimalFloat
//	  object will be copied into corresponding member variables
//	  of the copyDestination DecimalFloat object.
//
// Return Parameters
// -----------------
//
//	error
func (df *DecimalFloat) CopyOut(copyDestination *DecimalFloat) error {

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
		// Formats erorr message and error context for nil pointers
		// passed as Function input parameters.
		return errGenericCfg.GetErrorInputParameterNilPointer(
			"df == nil",
			"",
			"",
			"",
			"Invalid Pointer Receiver",
			"Error: Pointer Receiver 'df' is a nil pointer")

	}

	df.mu.Lock()

	defer df.mu.Unlock()

	if df.val == nil {

		return errGenericCfg.GetErrorInputParameterNilPointer(
			"df.val == nil",
			"",
			"",
			"",
			"host member variable 'val' is a nil pointer",
			"Error: host 'df' member variable 'val' is a nil pointer.\n'host' is invalid")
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

	copyDestination.mu.Lock()

	copyDestination.val = new(big.Float).SetPrec(df.val.Prec()).SetMode(df.val.Mode()).Set(df.val)

	copyDestination.targetFractionalDigits = df.targetFractionalDigits

	copyDestination.prec = df.prec

	copyDestination.mode = df.mode

	copyDestination.mu.Unlock()

	return nil
}

```



## Clone()

> **NOTE TO AGENT - MANDATORY**: 
> For the Clone() method: <u>Never</u> copy pointers to pointers. Always create a new object with equal values and set the receiving pointer to that new object. 
>
> ```go
> clonedDecimal.val = new(big.Float).SetMode(d.val.Mode()).Set(d.val)
> ```
>

### Key Points

1. **Clone()** methods require locking ***sync.Mutex*** objects.
2. **Clone()** methods should be configured as shown in the example below:

```go
// Clone returns a newly created *DecimalFloat object which is an
// exact clone of the host DecimalFloat object.
//
// The clone's 'val' is a deep copy of the host's 'big.Float',
// created under the host's mutex so concurrent readers and
// writers of the host never observe a partially-copied value.
// The returned clone is a brand-new object owned exclusively by
// the caller and is not locked.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// *DecimalFloat
// Pointer to a newly created DecimalFloat object containing
// duplicate member variable values to those in the host
// DecimalFloat object.
//
// error
func (df *DecimalFloat) Clone() (*DecimalFloat, error) {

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
		"Clone()")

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

	df.mu.Lock()

	defer df.mu.Unlock()

	cloned := new(DecimalFloat)

	if df.val == nil {

		return cloned, errGenericCfg.GetErrorInputParameterNilPointer(
			"df.val == nil",
			"",
			"",
			"",
			"host member variable 'val' is a nil pointer",
			"Error: host 'df' member variable 'val' is a nil pointer")
	}

	cloned.val = new(big.Float).SetPrec(df.prec).SetMode(df.val.Mode()).Set(df.val)

	cloned.targetFractionalDigits = df.targetFractionalDigits

	cloned.prec = df.prec

	cloned.mode = df.mode

	return cloned, nil
}

```

