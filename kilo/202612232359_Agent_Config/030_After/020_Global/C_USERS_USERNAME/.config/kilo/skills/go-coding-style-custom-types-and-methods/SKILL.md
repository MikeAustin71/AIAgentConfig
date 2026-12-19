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



## 2. Public Methods on Custom Types

Public methods on custom types are typically designed as public entry points to calculations, procedures and operations. This structure is preferred over global public standalone functions.

### Key Points:

1. Public methods on custom types are always created and inserted into the source file, under the custom type, **by method name in, alphabetical order**.

2. Public methods on custom types are always configured with mutex objects when those methods modify or read the custom type's internal structure data elements, or when those methods pass internal structure data elements to helper methods.

3. Public methods on custom types always use Pointer Receivers.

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

   

5. Public methods on custom types are configured as public entry points to calculations, procedures and operations. As such they perform initial input parameter validation and call internal private methods on custom types located in a separate source code file to perform the actual calculation, procedure or operation. 

6. Public methods on custom types are treated as ***top level*** methods and located in a source code file with a **_0010** file number component.

   Example:

   ```bash
   # Public entry point to lowest common denominator caclulation is located in source code file: LowestCommonDenom_0010.go. 
   
   # The mechanics of the lowest common denominator calculation are configured in a private method on
   # a custom type located in source code file: LowestCommonDenom_0020.go.
   
   ```

   

### Example Public Method on Custom Type:

```go

import (
    // Required for error handling
	ePref "github.com/MikeAustin71/errpref/v2"
)

//	LCDCalculation
//
//	Located in source code file LowestCommonDenom_0010.go
//	Contains method(s) designed to calculate lowest
//	common denominator.
type LCDCalculation struc {
	mu *sync.Mutex 
    lcdValue int
}

//	CalculateLCD
//
//	Calculates the Lowest Common Denominator for input
//	parameters, 'a' and 'b'.
//
//	# Input Parameters
//
//	a int
//	One of two 'int' values which be used to compute the
//	Lowest Common Denominator. If 'a' is zero, an error
//	is returned. 
//
//	b int
//	The second of two 'int' values which will be used to
//	compute Lowest Common Denominator. If 'b' is zero, an
//	error is returned.
//
//	# Return Parameters
//
//	int
//	The calculated Lowest Common Denominator based on input
//	parameters 'a' and 'b'.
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
                "LCDcalc", "", "", "",
                "Invalid method pointer receiver",
                "Error: Method pointer receiver is a nil pointer")
  
        return -1, err
    }
    
    LCDcalc.mu.Lock()
    
    defer LCDcalc.mu.Unlock()
    
    LCDcalc.lcdValue = -1
    
    if a == 0 {
        
        // GetErrorInputParameterOutOfRange()
        //
		// func (egc *ErrorGenericFactory) GetErrorInputParameterOutOfRange(
		//  parameter string,
		//  path string,
		//  fileName string,
		//  url string,
		//  errorContext string,
		//  errorMessage string) error
		err := errGenericCfg.GetErrorInputParameterOutOfRange(
			fmt.Sprintf("a=%d", a),
			"",
			"",
			"",
			"a is equal to zero",
			"Error: 'a' is invalid and out of range")

		return LCDcalc.lcdValue, err
	}
    
    if b == 0 {
        
        
		//func (egc *ErrorGenericFactory) GetErrorInputParameterOutOfRange(
		//  parameter string,
		//  path string,
		//  fileName string,
		//  url string,
		//  errorContext string,
		//  errorMessage string) error
		err := errGenericCfg.GetErrorInputParameterOutOfRange(
			fmt.Sprintf("b=%d", b),
			"",
			"",
			"",
			"b is equal to zero",
			"Error: 'b' is invalid and out of range")

        
        
		return LCDcalc.lcdValue, err
	}
    
    
    LCDcalc.lcdValue, err := new(lcdCalcMechanics).calcLCD(a, b)
    
    if err != nil {
        
        // func (egc *ErrorGenericFactory) GetErrorFromFunctionCall(
        //    calledFunctionType string,
        //    calledFunction string,
        //    errorContext string,
        //    errorMessage string,
        //    returnedCalledFunctionError error)
        //
		// Adds error context to errors returned by other 
        // Functions.
  		err2 := errGenericCfg.GetErrorFromFunctionCall(
			"lcdCalcMechanics",
			"calcLCD()",
			"",
			"",
			err)
       
        return LCDcalc.lcdValue, err2
    }
        
    return LCDcalc.lcdValue, nil
}


```



##  3. Private Methods on Custom Types

Private methods on custom types are typically designed as private entry points to source code which actually performs calculations, procedures and operations. This structure is preferred over global private standalone functions.

### Key Points

1. Private methods on custom types are always created and inserted into the source file, under the custom type, **by method name in, alphabetical order**.

2. Private methods on custom types are typically **not** configured with mutex objects.

3. Private methods on custom types always use Pointer Receivers.

4. Because all private methods use Pointer Receivers, all private methods must include ***nil*** guards to avoid ***panic*** errors.

   ```go
   func (lcdCalcMech *lowComDenomUtil020) calcLCD(a, b) (int, error){
   	
       // NewErrorGenericConfig()
       //
       // func (egc *ErrorGenericFactory) NewErrorGenericConfig(
       //    sourceFile string,
       //    parentType string,
       //    thisFunction string) *ErrorGenericFactory
       //
     	// Add identification information for this function
       errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
   		"LowestCommonDenom_0020.go",
   		"lowComDenomUtil020",
   		"calcLCD()")
       
       if lcdCalcMech  == nil {
           
         	// Handle Nil Pointer Receiver
           err:= errGenericCfg.GetErrorInputParameterNilPointer(
                   "lcdCalcMech", "", "", "",
                   "Invalid pointer receiver",
                   "Error: Method pointer receiver is nil")
     
           return -1, err
           
       }
       
       ...
   
   ```

   

5. Private methods on custom types do the actual heavy lifting for calculations, procedures and operations. The internal mechanics of calculations, procedures and operations are typically performed by private methods on custom types. 

6. Public methods on custom types typically call private methods on custom types.

7. When private methods on custom types need to call helper methods, they generally call other, lower level, private methods on private custom types. 

8. Private methods on custom types are treated as ***lower level*** methods. The first level of private methods on custom types is typically located in a source code file with a file number component beginning with **_0020**. 

9. As private methods on custom types are added in logical groups, they are generally located in lower tier levels with numbering components like **_0030**, **_0040**, **_0050** , etc.

10. Private methods grouped together in lower level files (**_0030**, **_0040**, **_0050** etc.) are generally encapsulated in private custom types.

### Example Private Method on Custom Type:

Notice the name of the private custom type is styled as **`lowComDenomUtil020`**. If the name for a new private custom type is not obvious, name after the top level type with suffix ***Util*** and the file number: ***lcdCalcUtil020***.

```go
// This type and method are located in source code file lowestCommonDenom_0020.go


import (
    // Required for error handling
	ePref "github.com/MikeAustin71/errpref/v2"
)

//	Type lcdCalcMechanics provides methods designed to 
//	calculate the lowest common denominator.
type lowComDenomUtil020 struc {}

//	calculateLCD
//
//	Calculates the Lowest Common Denominator for input
//	parameters, 'a' and 'b'.
//
//	# Input Parameters
//
//	a int
//	One of two 'int' values which be used to compute the
//	Lowest Common Denominator.
//
//	b int
//	The second of two 'int' values which will be used to
//	compute Lowest Common Denominator.
//
//	# Return Parameters
//
//	int
//	The calculated Lowest Common Denominator based on input
//	parameters 'a' and 'b'.
func (lcdCalcMech *lowComDenomUtil020) calcLCD(a, b) (int, error){
	
    // NewErrorGenericConfig()
    //
    // func (egc *ErrorGenericFactory) NewErrorGenericConfig(
    //    sourceFile string,
    //    parentType string,
    //    thisFunction string) *ErrorGenericFactory
    //
  	// Add identification information for this function
    errGenericCfg := new(ePref.ErrorGenericFactory).NewErrorGenericConfig(
		"LowestCommonDenom_0020.go",
		"lowComDenomUtil020",
		"calcLCD()")
    
    if lcdCalcMech  == nil {
        
      	// Handle Nil Pointer Receiver
        err:= errGenericCfg.GetErrorInputParameterNilPointer(
                "lcdCalcMech", "", "", "",
                "Invalid pointer receiver",
                "Error: Method pointer receiver is nil")
  
        return -1, err
        
    }
    
	if a == 0 || b == 0 {
		return 0
	}
    
	absA := a
    
	if absA < 0 {
		absA = -absA
	}
    
	absB := b
    
	if absB < 0 {
		absB = -absB
	}
    
    // call to private method on a custom type
    // Source located in LowestCommonDenom_0030.go
    gcdValue, err := new(GCDHelper).gcd(absA, absB)
    
    if err != nil {
       
        // func (egc *ErrorGenericFactory) GetErrorFromFunctionCall(
        //    calledFunctionType string,
        //    calledFunction string,
        //    errorContext string,
        //    errorMessage string,
        //    returnedCalledFunctionError error)
        //
		// Adds error context to errors returned by other 
        // Functions.
  		err2 := errGenericCfg.GetErrorFromFunctionCall(
			"GCDHelper",
			"gcd()",
			"",
			"",
			err)
       
        return -1, err2
    }
    
	return (absA * absB) / gcdValue, nil
}

```



## 4. Error Handling Conventions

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



## **5. Method Calling Constraints**

*   **NO Public-to-Public Calls**: Public Methods configured on a specific Custom Type **MUST NOT** call other Public Methods on that same Custom Type instance. No exceptions.
*   **Separation of Concerns**: Custom Types should generally contain either all Public Methods or all Private Methods. If a Public Method needs a helper, put the Private Method in a separate Custom Type source code file. 



## 6. After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`**

### **`go vet`**

Always run **go vet** on any source code file modifications and report any errors in an after action report to the user. 

### **`gofmt`**

You MUST run **`gofmt -w`** after creating, modifying or deleting any source code. This includes test files.

Afterward, you MUST run **`gofmt -l`** on all source code and report any defects in an after action report to the user. 
