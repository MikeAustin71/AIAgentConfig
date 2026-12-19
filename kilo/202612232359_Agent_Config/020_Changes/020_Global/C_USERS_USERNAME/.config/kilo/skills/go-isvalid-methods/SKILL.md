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



## 2. ***IsValidNoError()*** Method Design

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
// # None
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

	isValid, err := new(decimalFloatUtil070).isValidOnErrorDecimalFloat(
		df)

	if err != nil || !isValid {
		return false
	}

	return true
}
```

### Key Design Parameters

1. If the pointer receiver (***df***) is 'nil', ***IsValidNoError()*** always returns a boolean value of ***false***.
2. ***sync.Mutex*** locks are always engaged before calling the private helper method (***isValidOnErrorDecimalFloat()***).
3. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***.
4. ***IsValidNoError()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: go-***coding-style-custom-types-and-methods***)
5. The called private helper method (***isValidOnErrorDecimalFloat()***) will always return both a boolean value and an error. If the boolean value is ***false***, **OR** if the returned error is non-nil (***error != nil***) , ***IsValidNoError()*** always returns false.   ***IsValidNoError()*** will **ONLY** return a boolean value of ***true*** if the private helper method (***isValidOnErrorDecimalFloat()***) returns both a boolean value of ***true*** **AND** an error equal to nil (***error == nil***).



## 3. ***IsValidOnError()*** Method Design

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
// # None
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

	return new(decimalFloatUtil070).isValidOnErrorDecimalFloat(
		df)
}
```

### Key Design Parameters

1. Error Handling is performed according to standard **Error Handling Conventions** as outlined in skill ***go-coding-style-error-handling***.
2. Source Code Comments are always required in accordance with Standard Source Code Comment Conventions as outlined in skill ***go-coding-style-source-code-comments***.
3. ***IsValidOnError()*** never calls other public methods on the same custom type in the same source code file. (Reference Skill: ***go-coding-style-custom-types-and-methods***)
4. If the pointer receiver (***df***) is 'nil', ***IsValidOnError()*** always returns a non 'nil' error.
5. ***sync.Mutex*** locks are always engaged before calling the private helper method (***isValidOnErrorDecimalFloat()***).
6. The called private helper method (***isValidOnErrorDecimalFloat()***) will always return both a boolean value and an error. Both of these values, the boolean value and the error, are returned by ***IsValidOnError()***.



## 4. ***isValidOnError[Name of Parent Type\]()***

Both public methods ***IsValidNoError()*** and  ***IsValidOnError()*** call a private helper method to perform the actual validation operations. This private helper method is configured on a private custom type located in a lower tier source code file. Typically, ***isValidOnError[Name of Parent Type\]()*** is the only method in this lower tier source code file. This configuration ensures that ***isValidOnError[Name of Parent Type\]()*** will never violate the rule against calling another private method on the same private custom private type in the source code file (Reference Skill ***go-coding-style-custom-types-and-methods*** ) .

The place holder ***[Name of Parent Type\]()*** in the private helper method name ***isValidOnError[Name of Parent Type\]()*** refers to the name of the custom type for which the validation operation will be performed. In the example below ***isValidOnErrorDecimalFloat()*** performs validation on instances of the public custom type ***DecimalFloat***. Public methods ***IsValidNoError()*** and  ***IsValidOnError()***, configured on public custom type ***DecimalFloat***, both call private helper method ***isValidOnErrorDecimalFloat()*** for validation services. 

```go
// isValidOnErrorDecimalFloat performs validation tests on a single
// DecimalFloat object passed as input parameter 'decFloat'.
//
// If the DecimalFloat object is invalid, a value of 'false' and an
// error message describing the defect are returned.
//
// If the DecimalFloat object is valid, a values of 'true' and 'nil'
// are returned.
//
// Input Parameters
// ----------------
//
// decFloat *DecimalFloat
// A pointer to a DecimalFloat object. This object will be subjected
// to testing to determine if it is valid or invalid.
//
// Return Parameters
// -----------------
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
func (decFloatU070 *decimalFloatUtil070) isValidOnErrorDecimalFloat(decFloat *DecimalFloat) (bool, error) {

	errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"decimal_0007000.go",
		"decimalFloatUtil070",
		"isValidDecimalFloat()")

	if decFloatU070 == nil {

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
7. ***sync.Mutex*** locks are almost never used. ***isValidOnError[Name of Parent Type\]()*** relies on calling public methods to engage ***sync.Mutex*** locks as needed. 



## 5. IsValid Methods Always Comply With Standard Error Handling Conventions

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



## 6. Error Handling Conventions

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



## **7. Method Calling Constraints**

*   **NO Public-to-Public Calls**: Public Methods configured on a specific Custom Type **MUST NOT** call other Public Methods on that same Custom Type instance. No exceptions.
*   **Separation of Concerns**: Custom Types should generally contain either all Public Methods or all Private Methods. If a Public Method needs a helper, put the Private Method in a separate Custom Type source code file. 



## 8. After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`**

### **`go vet`**

Always run **go vet** on any source code file modifications and report any errors in an after action report to the user. 

### **`gofmt`**

You MUST run **`gofmt -w`** after creating, modifying or deleting any source code. This includes test files.

Afterward, you MUST run **`gofmt -l`** on all source code and report any defects in an after action report to the user. 

