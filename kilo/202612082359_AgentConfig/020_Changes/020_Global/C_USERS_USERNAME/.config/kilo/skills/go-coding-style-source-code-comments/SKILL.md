---
name: go-coding-style-source-code-comments
description: Use this skill ONLY when creating or configuring configuring source code comments in the 'Go' programming language. 
---

# go-coding-style-source-code-comments

## Agent Directive

> **MANDATORY**: Source Code Comments are required for all new Functions, Methods, Custom Types, and Interfaces. Explain *What* it is, *Why* it exists, and *Contracts/Assumptions*. Do not explain code line-by-line. <u>DO NOT USE Tabs, when indenting source code comments. Use spaces instead.</u>  Each source code comment line must NOT exceed 70-characters. Never bypass these rules.

---

## Source Code Comments

### **A. Type & Interface Comments**

Must begin with the Type/Interface name, form a complete sentence, and describe the purpose/behavior.

```go
// NaturalLogCalculator computes natural logarithms using AGM, Newton,
// or Taylor numerical methods.
type NaturalLogCalculator struct { ... }
```

### **B. Function & Method Comments**

Must follow this exact structure, including explicit "Input Parameters" and "Return Parameters" sections. Note that text starts 1-space from the comment mark ('//'):

```go
// NewFromFloatNumStr constructs an immutable DecimalFloat object
// sized to preserve at least targetFractionalDigits decimal places
// to the right of the decimal point in the encapsulated big.Float
// floating point numerical value.
//
// The input number string value is padded with a fixed number of
// trailing '0' fractional digit characters prior to parsing, thereby
// raising the parsed value's magnitude so that the derived working
// floating point precision retains the requested number of
// fractional digits.
//
// Input Parameters
// ----------------
//
// floatNumStr string
// A floating point numeric string value used to construct the
// returned DecimalFloat object. This number string must include a
// decimal point ('.') separating integer numerical digits from
// fractional numerical digits. Number strings which do NOT include a
// decimal point character will be treated as pure integer numerical
// values.
//
// If 'floatNumStr' is an empty string, an error is returned.
//
// targetFractionalDigits uint
// Number of base-10 fractional digits to be preserved by the
// constructed Decimal Float object.
//
// mode big.RoundingMode
// Rounding mode applied when the parsed value is rounded to
// the working precision.
//
// Return Parameters
// -----------------
//
// *DecimalFloat
// Pointer to the newly constructed DecimalFloat object
// encapsulating the floating point numerical value calculated
// from the input parameters.
//
// error
// If processing errors are encountered, this returned
// error object contains a descriptive error message.
func (df *DecimalFloat) NewFromFloatNumStr(
	floatNumStr string,
	targetFractionalDigits uint,
	mode big.RoundingMode) (*DecimalFloat, error)
```

### C. Package Comments

Every package should have a package comment placed immediately above the `package` clause. [[1](https://go.dev/doc/comment)]

- **Single-file packages.** Put the comment directly above `package <name>` in your main file.
- **Multi-file packages.** Place the package comment in a dedicated file named `doc.go` (containing only the comment and the `package <name>` line) so it is easy to locate.
- **Naming rule.** Always begin the first sentence with `Package <name>`. [[1](https://go.dev/doc/comment)]

```go
// Package errpref provides structured error formatting and contextual
// wrapping utilities for multi-layer applications.
package errpref
```

## Source Code Comment Text Line Length

Each line of source comment text **MUST** not exceed 70 characters.
Lines which exceed 70-characters should be separated at the previous
word and continued on the next line.
