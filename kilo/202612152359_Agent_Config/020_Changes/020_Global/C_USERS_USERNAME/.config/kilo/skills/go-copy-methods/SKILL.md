---
name: go-copy-methods
description: Use this skill ONLY when configuring copy and clone methods on custom types. 
---



# Copy Methods: CloneNoError(), CloneOnError(), CopyIn() and CopyOut()  Method Configuration Guidelines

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



## Background

### Copy Methods Are Required

When public methods are configured on custom types, and are additionally configured sync.Mutex objects, they cannot be copied using a simple copy operation. 

```go
// Example: Custom Type configured with a sync.Mutex
type DecimalFloat struct {
	mu                     sync.Mutex
	val                    *big.Float
	isValid                bool
	targetFractionalDigits uint
	prec                   uint
	mode                   big.RoundingMode
}

...

// SetTargetFractionalDigits sets the internal DecimalFloat member
// variable 'targetFractionalDigits'. This 'uint' value is used to 
// control the number of fractional digits to the right of the
// decimal point maintained by the DecimalFloat floating point
// numerical value.
//
// # Input Parameters
//
// targetFractionalDigits uint 
// The number of fractional digits of accuracy that will be
// maintained an output on demand by the host DecimalFloat
// object.
//
// # Return Parameters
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


	df.mu.Lock() // <-- sync.Mutex Object

	defer df.mu.Unlock() // <-- sync.Mutex Object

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

## The Copy Operations Workhorse: ***cloneInto()***

All of the public copy operations call a single private helper method configured on a private custom type located in a lower tier source code file. This method is named, ***cloneInto()***.

An example of ***cloneInto()*** is shown below:

```go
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
// # Input Parameters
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
// # Return Parameters
//
// error
// Returns 'nil' on success.  Returns a non-nil error if the
// pointer receiver is nil, if either input object is a nil
// pointer, if the source object fails validation, or if any
// copy operation fails.
func (decFloatU060 *decimalFloatUtil060) cloneInto(source *DecimalFloat, dest *DecimalFloat) error {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimal_0007000.go",
		"decimalFloatUtil070",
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

	isValid, err := new(decimalFloatUtil070).isValidOnErrorDecimalFloat(source)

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

### Key Design Parameters

1. ***cloneInto()*** copy/cloning operations are unique and customized to the design and function of the Parent Type objects on which copy/cloning operations will be performed.
2. It quite common for ***cloneInto()*** methods to call other private or public helper methods configured on separate custom types and stored in separate source code files.
3. ***cloneInto()***  never calls other methods on the same custom type in the same source code file. (Reference Skill: go-***coding-style-custom-types-and-methods***).  
4. Error Handling is performed according to standard **Error Handling Conventions** as outlined in skill ***go-coding-style-error-handling***.
5. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***.
6. ***sync.Mutex*** locks are almost never used. ***cloneInto()*** relies on calling public methods to engage ***sync.Mutex*** locks as needed.
7. If the pointer receiver (***decFloatU060***) is 'nil', ***cloneInto()*** always returns a non 'nil' error.



## ***CloneNoError()***

***CloneNoError()*** is the first of the public facing method copy method.  It is distinguished by the fact that it does NOT return an error. If errors are encountered, an invalid type is returned instead, This invalid type can later be evaluated and classified by calling ***IsValid()*** methods (Reference Skill: ***go-isvalid-methods***) .

### Key Design Parameters

1. The ***CloneNoError()*** method is unique in that is does not require, and does not use, locking ***sync.Mutex*** objects. 
2. The ***CloneNoError()*** method does not return an ***error*** object. If errors are identified, ***CloneNoError()*** returns an invalid version of the cloned object.
3. ***CloneNoError()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: ***go-coding-style-custom-types-and-methods***)
4. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill, ***go-coding-style-source-code-comments***.
5. If the pointer receiver (***df***) is 'nil', ***CloneNoError()*** always returns an invalid version of the cloned object.



### ***CloneNoError()*** methods should be configured as shown in the example below:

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
// None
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



## CloneOnError()

### Key Design Parameters

1. ***CloneOnError()*** methods require locking ***sync.Mutex*** objects.
2. ***CloneOnError()*** always returns an error object.
3. If the pointer receiver (***df***) is 'nil', ***CloneOnError()*** always returns a non-nil error.
4. Error Handling is performed according to standard **Error Handling Conventions** as outlined in skill ***go-coding-style-error-handling***.
5. ***CloneOnError()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: ***go-coding-style-custom-types-and-methods***) 
6. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***. 
7. If the ***CloneOnError()*** pointer receiver is nil, an error is returned.

### ***CloneOnError()*** methods should be configured as shown in the example below:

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
// None
//
// # Return Parameters
//
// *DecimalFloat
// Pointer to a newly created DecimalFloat object containing
// duplicate member variable values to those in the host
// DecimalFloat object.
//
// error
// If no errors are encounted during processing, this parameter
// will be set to 'nil'. Otherwise, an appropriate error
// message will be retunred in the error object.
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



## ***CopyIn()***

***CopyIn()*** is one of the four public facing copy methods.

### Key Design Parameters

1. **CopyIn()** methods are always configured with locking ***sync.Mutex*** objects.
2. ***CopyIn()*** methods always lock the ***sync.Mutex*** object on the host object.
3. **CopyIn()** methods always lock the ***sync.Mutex*** object on the incoming ***copySource*** object as shown in the following example. 
4. Error Handling is performed according to standard **Error Handling Conventions** as outlined in skill ***go-coding-style-error-handling***.
5. If the pointer receiver (***df***) is 'nil', ***CopyIn()*** always returns a non-nil error.
6. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***.
7. ***CopyIn()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: ***go-coding-style-custom-types-and-methods***)



### **CopyIn()** methods should be configured as shown in the example below:

```go
// CopyIn receives an incoming 'DecimalFloat' object (copySource)
// and copies those structure member variable values into the
// structure member variables of the host, or receiving,
// 'DecimalFloat' object.
//
// # Input Parameters
//
// copySource *DecimalFloat
// 'Member variable values from this DecimalFloat object will
// be copied into the corresponding member variables of the
// host, or receiving, DecimalFloat object.'
//
// # Return Parameters
//
// error
// If no errors are encounted during processing, this parameter
// will be set to 'nil'. Otherwise, an appropriate error
// message will be retunred in the error object.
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

	copySource.mu.Lock()

	defer copySource.mu.Unlock()

	err := new(decimalFloatUtil060).cloneInto(copySource, df)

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
		return errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil060",
			"cloneInto(copySource, df)",
			"Copy copySource -> df (a.k.a. Copy Destination)",
			"Copy operation failed",
			err)
	}

	return nil
}

```



## ***CopyOut()***

***CopyOut()*** is another of the four public facing copy methods.

### Key Design Parameters

1. **CopyOut()** methods require locking ***sync.Mutex*** objects.

2. **CopyOut()** methods always lock the ***sync.Mutex*** object on the outgoing ***copyDestination*** object as shown in the following example. 

3. Error Handling is performed according to standard **Error Handling Conventions** as outlined in skill ***go-coding-style-error-handling***.

4. If the pointer receiver (***df***) is 'nil', ***CopyOut()*** always returns a non-nil error.

5. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***.

6. **CopyOut()** never calls other public methods on the same custom type in the same source code file. (Reference Skill: ***go-coding-style-custom-types-and-methods***)

   

### **CopyOut()** methods should be configured as shown in the example below:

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
// error
// If no errors are encounted during processing, this parameter
// will be set to 'nil'. Otherwise, an appropriate error
// message will be retunred in the error object.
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

	defer copyDestination.mu.Unlock()

	err := new(decimalFloatUtil060).cloneInto(df, copyDestination)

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
		return errGenericCfg.GetErrorFromFunctionCall(
			"decimalFloatUtil060",
			"cloneInto(df, copyDestination)",
			"Copy df (a.k.a. 'source) -> copyDestination",
			"Copy operation failed",
			err)
	}

	return nil
}
```



## Copy/Clone Methods Always Comply With Standard Error Handling Conventions

The following the Error Handling Conventions are located in the ***doc.go*** File.

```go
// # Error Handling Conventions
//
// All public and private methods follow the project error-handling
// conventions defined in skill 'go-coding-style-error-handling'
// using configurations created via
// [errpref.ErrorGenericFactory.NewErrorGenericConfig]:
//
//   - Nil pointer receivers or arguments produce an
//     [errpref.ErrorInputParameterNilPointer] error via
//     [errpref.ErrorGenericFactory.GetErrorInputParameterNilPointer].
//   - Out-of-range input parameters produce an
//     [errpref.ErrorInputParameterOutOfRange] error via
//     [errpref.ErrorGenericFactory.GetErrorInputParameterOutOfRange].
//   - Subordinate function errors are wrapped in an
//     [errpref.ErrorFromFunctionCall] error via
//     [errpref.ErrorGenericFactory.GetErrorFromFunctionCall].
//   - Validation or internal logic failures produce either a wrapped
//     validator error or an [errpref.ErrorNativeToFunction] error via
//     [errpref.ErrorGenericFactory.GetErrorNativeToFunction],
//     depending on the method.
//
// Methods that return (value, error) pairs, where the value is a
// bool or string, return the zero value alongside the non-nil error.
```



