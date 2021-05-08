# Naming Conventions

## Variables, functions

### All variables, functions (except test functions) must use camelCase.

**Example:**

`$salaryOfEmployee;`

`$addressOfManager;`

`$nameOfCustomer;`

`public static function totalAmount() {`

`.....`

`}`

`public static function totalProfit() {`

`.....`

`}`

## Constants
### Constants must be uppercase with spaces delimited by underscores.

**Example:**

`$MAX_ITEM `

`$TOTAL `

## Classes, constructors
### Constructor functions and class names must use PascalCase.

**Example:**

`class ThisClass {`

`.....`

`}`
## Booleans
### Boolean type variables should ideally start with “is/has/have”.
**Example:**

`$isMedicineAvailable = True;`

# Braces
### Starting braces should be placed on the same line as the statement, NOT a on new line.
**Example:**

`public static function sum(a, b) {`

`.....`

`}`

# Indentation
### Since all members are using the same environment, "Tab" should be used.
**Example:**

`if (full) {`


	`url = 'facebook' + url;`

`}`

# Spacing
### Use single white spaces around operators.
**Example:**

`//Good a = b + c;`

`//Bad  a=b+c;`

## Test functions
### All test functions must use the following format.

`test_MethodName_StateUnderTest_ExpectedBehavior() {`

`.....`

`}`

**Example:**

`test_isAdult_AgeLessThan18_False() {`

`.....`

`}`