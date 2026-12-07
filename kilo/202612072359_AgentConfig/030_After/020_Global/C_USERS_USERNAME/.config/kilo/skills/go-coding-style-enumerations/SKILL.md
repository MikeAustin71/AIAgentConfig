---
name: go-coding-style-enumerations
description: Use this skill ONLY when configuring Enumerations in the 'Go' programming language. 
---

# go-coding-style-enumerations

## Agent Directive
> **MANDATORY**: When generating or refactoring Go code, AI Agents must adhere to the following conventions for declaring, initializing, and managing enumerated types (a.k.a. enums).

---

## Enumeration Specifications

### 1. Custom Type Definition

* Always define a custom underlying integer type (typically `int` or `uint8`) for the enumeration:

  ```go
  type <TypeName> int
  ```

### 2. Numbering Scheme

* **Always begin enumerations with a value of `0`** using `iota`.
* The `0` value is always reserved for the ***invalid*** state.

### 3. Constant Naming Conventions

* **Exported (Public) Constants**: Use **PascalCase**.

  ```go
  const MaxPacketSize = 512
  ```

* **Unexported (Private) Constants**: Use **lowerCamelCase**.

  ```go
  const maxBufferSize = 1024
  ```

* Enum constants should follow this visibility standard depending on whether they need to be accessed outside their package.

### 4. Accompanying String Array

* Every ***enum*** declaration **must** be accompanied by a fixed-size string array (or slice) containing the textual representations of the enum constants.
* Because enums start at index `0` and index `0` always signals an invalid value, index `0` of the string array **must always be `"INVALID"`**.
* Implement a `String()` method on the ***enum*** type implementing `fmt.Stringer` that safely indexes into this array and returns `"INVALID"` (index 0) for out-of-range values.

### 5. All Enumeration Methods Must Use Pointer Receivers

All methods on enumeration types must use pointer receivers. In the following example, the pointer receiver ***`nst`*** is first tested for a ***nil*** value.

```go
// AreEqual reports whether the host NumericSignType value and
// the guest NumericSignType value hold the same sign state.
//
// Input Parameters
// ----------------
//
// guestValue *NumericSignType
// The guest value whose sign state is compared to that of the
// host value for equality.
//
// Return Parameters
// -----------------
//
// bool
//
// Returns true if both sign values are equal, otherwise false.
func (nst *NumericSignType) AreEqual(guestValue *NumericSignType) bool {

    // If nst pointer receiver is nil,
    // take action.
	if nst == nil {
		return false
	}

	if int(*nst) == int(*guestValue) {
		return true
	}

	return false
}

```



### 6. All Enumeration Methods Must Have ***nil*** Guards for Pointer Receivers as Shown Above

### 7. All Enumeration Methods Must Be Listed by Name In Alphabetical Order

All methods in a given source code file should be listed in that source file by name in alphabetical order. 

### 8. Required Methods

Enumerations ***MUST*** be configured with the following methods as shown in the ***Reference Example*** below:

***AreEqual(guestValue \*NumericSignType) bool***

***Clone() \*NumericSignType***

***CopyIn(sourceNumSignType \*NumericSignType)***

***CopyOut(destinationNumSignType \*NumericSignType)***

***CopyOut(destinationNumSignType \*NumericSignType) error***

***IsValid() bool***

***`Is` Methods testing for the existence of each constant. See IsNegative() bool, IsPositive() bool*** below.

**A 'New' method returning an empty version of the Enumeration Type. Example *NewNumericSignType() NumericSignType***



******



## Reference Example

Below is the required implementation pattern for a public ***enum*** named `RoundingType` containing the elements `AwayFromZero`, `BankersRounding`, and `Truncation`.

```go
package floatmech

import "errors"

// NumericSignType
//
// Represents the sign of a numeric value as Negative, Zero, or Positive.
type NumericSignType int

// NegativeSignValue, ZeroValue, PositiveSignValue
//
// Enumerated constants representing the possible sign states of a numeric value.
const (
	InvalidSignValue NumericSignType = iota
	NegativeSignValue
	PositiveSignValue
)

// NumericSignTypeNames
//
// Maps NumericSignType values to their string representations.
var NumericSignTypeNames = [...]string{
	"Invalid Sign",
	"Negative",
	"Positive",
}

// AreEqual reports whether the host NumericSignType value and
// the guest NumericSignType value hold the same sign state.
//
// Input Parameters
// ----------------
//
// guestValue *NumericSignType
// The guest value whose sign state is compared to that of the
// host value for equality.
//
// Return Parameters
// -----------------
//
// bool
//
// Returns true if both sign values are equal, otherwise false.
func (nst *NumericSignType) AreEqual(guestValue *NumericSignType) bool {

	if nst == nil {
		return false
	}

	if int(*nst) == int(*guestValue) {
		return true
	}

	return false
}

// Clone returns a new NumericSignType pointer containing a copy
// of the receiver's value.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// *NumericSignType
// Returns a pointer to a new NumericSignType value copied from
// the receiver. If the receiver is nil, returns a pointer to
// InvalidSignValue.
func (nst *NumericSignType) Clone() *NumericSignType {

	var numSignType NumericSignType

	if nst == nil {

		numSignType = InvalidSignValue

		return &numSignType
	}

	numSignType = *nst

	return &numSignType
}

// CopyIn receives an incoming NumericSignType object
// (sourceNumSignType)	and copies its value into the host, or
// receiving, NumericSignType object.
//
// Input Parameters
// ----------------
//
// sourceNumSignType *NumericSignType
// Value from this NumericSignType object will be copied into
// the host, or receiving, NumericSignType object.
//
// Return Parameters
// -----------------
//
// error
// Returns nil on success, or an error if the receiver or input
// parameter is a nil pointer.
func (nst *NumericSignType) CopyIn(sourceNumSignType *NumericSignType) error {

	if nst == nil {
		return errors.New("host NumericSignType.CopyIn() has nil pointer receiver")
	}

	if sourceNumSignType == nil {
		return errors.New("input parameter sourceNumSignType is a nil pointer")
	}

	*nst = *sourceNumSignType

	return nil
}

// CopyOut copies the host NumericSignType value into the value
// of the destination NumericSignType object.
//
// Input Parameters
// ----------------
//
// destinationNumSignType *NumericSignType
// The host NumericSignType value will be copied into the value
// of that destination NumericSignType object.
//
// Return Parameters
// -----------------
//
// error
// Returns nil on success, or an error if the receiver or that
// input parameter is a nil pointer.
func (nst *NumericSignType) CopyOut(destinationNumSignType *NumericSignType) error {

	if nst == nil {
		return errors.New("host NumericSignType CopyOut() has nil pointer receiver")
	}

	if destinationNumSignType == nil {
		return errors.New("error: Input parameter destinationNumSignType is nil pointer")
	}

	*destinationNumSignType = *nst

	return nil
}

// IsNegative
//
// Returns true if the NumericSignType value is NegativeSignValue.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// bool
//
//	Returns true if the value is NegativeValue, otherwise false.
func (nst *NumericSignType) IsNegative() bool {

	if nst == nil {
		return false
	}

	if *nst == NegativeSignValue {
		return true
	}

	return false
}

// IsPositive
//
// Returns true if the NumericSignType value is PositiveSignValue.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// bool
//
//	Returns true if the value is PositiveValue, otherwise false.
func (nst *NumericSignType) IsPositive() bool {

	if nst == nil {
		return false
	}

	if *nst == PositiveSignValue {
		return true
	}

	return false
}

// IsValid
//
// Returns true if the NumericSignType value is NegativeSignValue or
// PositiveSignValue.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// bool
//
//	Returns true if the value is a valid sign state, otherwise false.
func (nst *NumericSignType) IsValid() bool {

	if nst == nil {
		return false
	}

	switch *nst {

	case NegativeSignValue:
		return true

	case PositiveSignValue:
		return true

	default:
		return false
	}

}

// NewNumericSignType creates and returns a new NumericSignType
// value initialized to InvalidSignValue.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// *NumericSignType
//
// Returns a pointer to a new NumericSignType value that is
// initialized to InvalidSignValue.
func (nst *NumericSignType) NewNumericSignType() *NumericSignType {

	var numSignType NumericSignType

	numSignType = InvalidSignValue

	return &numSignType
}

// SetInvalid
//
// Sets the NumericSignType value to InvalidSignValue.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// None
func (nst *NumericSignType) SetInvalid() {

	if nst == nil {
		return
	}

	*nst = InvalidSignValue
}

// SetNegative
//
// Sets the NumericSignType value to NegativeSignValue.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// None
func (nst *NumericSignType) SetNegative() {

	if nst == nil {
		return
	}

	*nst = NegativeSignValue
}

// SetPositive
//
// Sets the NumericSignType value to PositiveSignValue.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// None
func (nst *NumericSignType) SetPositive() {

	if nst == nil {
		return
	}

	*nst = PositiveSignValue
}

// String
//
// Returns the string representation of the NumericSignType value.
//
// Input Parameters
// ----------------
//
// # None
//
// Return Parameters
// -----------------
//
// string
//
//	Returns the string representation of the NumericSignType value.
func (nst *NumericSignType) String() string {

	if nst == nil {
		return "None - INVALID"
	}

	switch *nst {

	case 1:
		return "Negative"

	case 2:
		return "Positive"

	default:
		return "None - INVALID"

	}
}

```

---

## Agent Enforcement Checklist

- [ ] Enum starts at `0` using `iota`.
- [ ] Exported constants use PascalCase; unexported constants use lowerCamelCase.
- [ ] A corresponding string array is defined.
- [ ] An invalid Index for the string array explicitly returns the string  `INVALID`.
- [ ] All methods use pointer receivers.
- [ ] All methods are listed by alphabetically by name in the source code file.
- [ ] An IsValid() method is included returning `true` or `false`.
- [ ] A safe `String()` method bounds-checks the value. Invalid values trigger returned string of `INVALID`