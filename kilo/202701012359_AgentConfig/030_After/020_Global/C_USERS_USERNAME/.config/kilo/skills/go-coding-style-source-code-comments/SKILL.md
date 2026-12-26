---
name: go-coding-style-source-code-comments
description: Use this skill ONLY when creating or configuring source code comments in the 'Go' programming language.
---

# go-coding-style-source-code-comments

## Agent Directive

> **MANDATORY**: Source Code Comments are required for all new Functions, Methods, Custom Types, and Interfaces. Explain *What* it is, *Why* it exists, and *Contracts/Assumptions*. Do not explain code line-by-line. <u>DO NOT USE Tabs, when indenting source code comments. Use spaces instead.</u> Each source code comment line must NOT exceed 70-characters. After creating or modifying source code comments, always run the ***go*** command ***gofmt***. Never bypass these rules.

---



## Official Go Comments Formatting Specification Documentation Path

**`Official Go Comments Formatting Specification`**: Read or search **`F:\Go_Knowledge\doc_comments\go_doc_comments_spec.md`**



## Go Doc Comment Formatting Rules

Follow the official specification so `go doc`, `pkgsite`, and IDEs render documentation cleanly:

- **Headings:** Use a single `# ` followed by one space (e.g., `// # Input Parameters`), surrounded by blank `//` lines. Do **not** use underline patterns (`----`) or Markdown subheadings (`##`, `###`).
- **Lists:** Start list items with `- `, `+ `, `* `, or `1. ` indented with spaces only (no tabs).
- **Code Blocks:** Indent preformatted code blocks with spaces (never tabs) relative to the surrounding comment text.
- **Symbol Links:** Wrap exported package symbols in brackets (`[SymbolName]` or `[pkg.SymbolName]`) to generate automatic documentation links [See 5. Symbol Links below](#5. Symbol Links) .
- **No Raw Markdown Styling:** Do **not** use `**bold**`, `*italics*`, or backticks (`` `code` ``) inside Go doc comments, as Go renders them as literal characters.

---

## 1. Source Code Comments

### **A. Type & Interface Comments**

Must begin with the Type/Interface name, form a complete sentence, and describe the purpose/behavior.

```go
// NaturalLogCalculator computes natural logarithms using AGM, Newton,
// or Taylor numerical methods.
type NaturalLogCalculator struct { ... }
```

### **B. Function & Method Comments**

Must follow this exact structure, including explicit `# Input Parameters` and `# Return Parameters` headings. Note that text starts 1-space from the comment mark (`//`) and every comment line stays within 70 characters:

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
// # Input Parameters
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
// # Return Parameters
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

### **C. Package Comments**

Every package should have a package comment placed immediately above the `package` clause.

- **Single-file packages:** Put the comment directly above `package <name>` in your main file.
- **Multi-file packages:** Place the package comment in a dedicated file named `doc.go` (containing only the comment, the `package <name>` line, and any blank `_` imports needed to resolve cross-package doc links) so it is easy to locate.
- **Naming rule:** Always begin the first sentence with `Package <name>`.

```go
// Package errpref provides structured error formatting and contextual
// wrapping utilities for multi-layer applications.
package errpref
```



## 2. Source Code Comment Text Line Length

Each line of source comment text **MUST** not exceed 70 characters.
Lines which exceed 70-characters should be separated at the previous
word and continued on the next line.



## 3. Showing 'None' Under Input Parameters and Return Parameters

The "**// None**" comment is often used in conjunction with the source code comment headings **`# Input Parameters`** or **`# Return Parameters`** to signal that no parameters are required.

When **"// None"** is placed under **`# Input Parameters`** or **`# Return Parameters`**, running ***gofmt*** on the file will cause **"// None"** to be converted to **"// # None**". This behavior is described as an "unintended side effect of Go's legacy heading conversion rules introduced in Go 1.19". The workaround fix is to format **None** with a period after **None**. Therefore, when formatting **None** under **`# Input Parameters`** or **`# Return Parameters`**, format it as, "***// None.***"

### Example Bad Formatting For ***None***

```
   ...
// # Input Parameters
//
// # None
//
// # Return Parameters
//
// # None
   ...

```

### Example Correct Formatting ***None***

```
   ...
// # Input Parameters
//
// None.
//
// # Return Parameters
//
// None.
   ...

```





## 4. Always, Run ***gofmt*** Command After Creating or Modifying Source Code Comments.

After Creating or Modifying a Source Code Comment, or a series of Source Code Comments, always run the ***gofmt*** command on the source code file in which the Source Code Comment(s) were created or modified.

Detailed information on the ***gofmt*** command can be found by reading or searching the documentation file: Read or search **`F:\Go_Knowledge\doc_comments\go_doc_comments_spec.md`**.



## 5. Symbol Links

Wrap exported package symbols in brackets (`[SymbolName]` or `[pkg.SymbolName]`) to generate automatic documentation links.

The following guidelines for  ***Links*** and ***Doc Links*** were taken directly from official ***go*** documentation **[https://go.dev/ - Doc Comment](https://go.dev/doc/comment)**.

#### Example Usage

```go
// # Input Parameters
//
// [*DecimalInt]
// A pointer to an instance of DecimalInt which will provide the
// numerical value for conversion to a type DecimalFloat.
//  
// # Return Parameters
//
// [*DecimalFloat]
// Pointer to the newly constructed DecimalFloat object
// encapsulating the floating point numerical value calculated
// from the input parameters.
//
// error
// If processing errors are encountered, this returned error object
// contains a descriptive error message.

```

### [Links](https://go.dev/doc/comment#links)

A span of unindented non-blank lines defines link targets when every line is of the form “[Text]: URL”. In other text in the same doc comment, “[Text]” represents a link to URL using the given text—in HTML, <a href="URL">Text</a>. For example:

```go
// Package json implements encoding and decoding of JSON as defined in
// [RFC 7159]. The mapping between JSON and Go values is described
// in the documentation for the Marshal and Unmarshal functions.
//
// For an introduction to this package, see the article
// “[JSON and Go].”
//
// [RFC 7159]: https://tools.ietf.org/html/rfc7159
// [JSON and Go]: https://golang.org/doc/articles/json_and_go.html
package json
```

By keeping URLs in a separate section, this format only minimally interrupts the flow of the actual text. It also roughly matches the Markdown [shortcut reference link format](https://spec.commonmark.org/0.30/#shortcut-reference-link), without the optional title text: a link starts at the right-most (innermost) “[” and ends with the first “]” following it. For example, in “… [Text [Link] …”, “[Link]” represents the link, not “[Text [Link]”.

If there is no corresponding URL declaration, then (except for doc links, described in the next section) “[Text]” is not a hyperlink, and the square brackets are preserved when displayed. Each doc comment is considered independently: link target definitions in one comment do not affect other comments.

Although link target definition blocks may be interleaved with ordinary paragraphs, gofmt moves all link target definitions to the end of the doc comment, in up to two blocks: first a block containing all the link targets that are referenced in the comment, and then a block containing all the targets *not* referenced in the comment. The separate block makes unused targets easy to notice and fix (in case the links or the definitions have typos) or to delete (in case the definitions are no longer needed).

Plain text that is recognized as a URL is automatically linked in HTML renderings.

### [Doc links](https://go.dev/doc/comment#doclinks)

Doc links are links of the form “[Name1]” or “[Name1.Name2]” to refer to exported identifiers in the current package, or “[pkg]”, “[pkg.Name1]”, or “[pkg.Name1.Name2]” to refer to identifiers in other packages.

For example:

```go
package bytes

// ReadFrom reads data from r until EOF and appends it to the buffer, growing
// the buffer as needed. The return value n is the number of bytes read. Any
// error except [io.EOF] encountered during the read is also returned. If the
// buffer becomes too large, ReadFrom will panic with [ErrTooLarge].
func (b *Buffer) ReadFrom(r io.Reader) (n int64, err error) {
    ...
}
```

The bracketed text for a symbol link can include an optional leading star, making it easy to refer to pointer types, such as [*bytes.Buffer].

When referring to other packages, “pkg” can be either a full import path or the assumed package name of an existing import. The assumed package name is either the identifier in a renamed import or else [the name assumed by goimports](https://pkg.go.dev/golang.org/x/tools/internal/imports#ImportPathToAssumedName). (Goimports inserts renamings when that assumption is not correct, so this rule should work for essentially all Go code.) For example, if the current package imports encoding/json, then “[json.Decoder]” can be written in place of “[encoding/json.Decoder]” to link to the docs for encoding/json’s Decoder. If different source files in a package import different packages using the same name, then the shorthand is ambiguous and cannot be used.

A “pkg” is only assumed to be a full import path if it starts with a domain name (a path element with a dot) or is one of the packages from the standard library (“[os]”, “[encoding/json]”, and so on). For example, `[os.File]` and `[example.com/sys.File]` are documentation links (the latter will be a broken link), but `[os/sys.File]` is not, because there is no os/sys package in the standard library.

To avoid problems with maps, generics, and array types, doc links must be both preceded and followed by punctuation, spaces, tabs, or the start or end of a line. For example, the text “map[ast.Expr]TypeAndValue” does not contain a doc link.



## 6. Documenting Error Handling Conventions in Source Code Comments

When describing Error Handling in source code comments, it may be necessary or appropriate to notify users of the error handling conventions applied across the entire project.

### Error Handling Conventions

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



## 7. After Creating, Modifying or Deleting any Source Code Always Follow These Procedures and Run These Commands

Load skill ***go-coding-test-guidelines*** and reference:

###  ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run **`go vet` and ** **`gofmt`** 

### ***go-coding-test-guidelines*** - After Creating, Modifying or Deleting any Source Code Always Run Tests
