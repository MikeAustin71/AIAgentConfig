---
name: go-coding-style-enumerations
description: Use this skill ONLY when configuring Enumerations in the 'Go' programming language. 
---

# go-coding-style-enumerations

## Agent Directive
> **MANDATORY**: When generating or refactoring Go code, AI Agents must adhere to the following conventions for declaring, initializing, and managing enumerated types (a.k.a. enums).

---



## 1. New Enumeration Architecture Design

The **`go-coding-style-enumerations`** skill is being revised and updated. The new ***enumeration*** architecture design will be based on type ***LeadingNumericSignType*** located in source code file: **`\floatmech\leadingNumericSignType_0001000.go`**

Helper methods for type ***LeadingNumericSignType*** are located in source code files: 

**`\floatmech\leadingNumericSignType_0002000.go`**

**`\floatmech\leadingNumericSignType_0003000.go`**

**`\floatmech\leadingNumericSignType_0004000.go`**

**`\floatmech\leadingNumericSignType_0005000.go`**

**`\floatmech\leadingNumericSignType_0006000.go`**



## 2. Standard Enumeration Public Method Names

Be advised, this list is still under development.

These are the naming structures and method signatures for standard public methods.  **`LeadingNumericSignType`** is the place holder for the enumeration type name.

```go
func (lnst *LeadingNumericSignType) AreEqual(guestValue *LeadingNumericSignType) (bool, error)
func (lnst *LeadingNumericSignType) CloneNoError() *LeadingNumericSignType
func (lnst *LeadingNumericSignType) CloneOnError() (*LeadingNumericSignType, error)
func (lnst *LeadingNumericSignType) CopyIn(copySource *LeadingNumericSignType) error
func (lnst *LeadingNumericSignType) CopyOut(copyDestination *LeadingNumericSignType)

func (lnst *LeadingNumericSignType) IsValidNoError() bool

func (lnst *LeadingNumericSignType) IsValidOnError() (bool, error)

func (lnst *LeadingNumericSignType) NewLeadingNumericSignType() *LeadingNumericSignType
String() string

func (lnst *LeadingNumericSignType) SetInvalidLeadingSign() // Sets the current instance of the enumeration to an invalid state
```



## 3. Variable Enumeration Public Method Names

In addition to the standard enumeration public methods, each enumeration type will be configured 'is-getter' and 'setter' methods for each of the constants associated with the specific enumeration type.

### Example: Is-Getter Methods

```
func (lnst *LeadingNumericSignType) IsImpliedPlusSign() bool
func (lnst *LeadingNumericSignType) IsLeadingMinus()
func (lnst *LeadingNumericSignType) IsLeadingPlus() bool
func (lnst *LeadingNumericSignType) IsLeadingTrailingParen() bool
```



### Example: Setter Methods

```go
func (lnst *LeadingNumericSignType) SetImpliedPlusSign()
func (lnst *LeadingNumericSignType) SetLeadingMinusSign()
func (lnst *LeadingNumericSignType) SetLeadingPlusSign()
func (lnst *LeadingNumericSignType) SetLeadingTrailingParenSigns()
```



## 4. Error Handling Conventions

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



## **5. Method Calling Constraints**

*   **NO Public-to-Public Calls**: Public Methods configured on a specific Custom Type **MUST NOT** call other Public Methods on that same Custom Type instance. No exceptions.
*   **Separation of Concerns**: Custom Types should generally contain either all Public Methods or all Private Methods. If a Public Method needs a helper, put the Private Method in a separate Custom Type source code file. 



## 6. After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`**

### **`go vet`**

Always run **go vet** on any source code file modifications and report any errors in an after action report to the user. 

### **`gofmt`**

You MUST run **`gofmt -w`** after creating, modifying or deleting any source code. This includes test files.

Afterward, you MUST run **`gofmt -l`** on all source code and report any defects in an after action report to the user.  