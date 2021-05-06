# Naming Conventions

## Variables, functions and methods

### All variables, functions and methods must use camelCase.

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

`MAX_ITEM `

`TOTAL `

## Classes, constructors
### Constructor functions and class names must use PascalCase.

**Example:**

`class ThisClass`

`{`

`.....`

`}`
## Booleans
### Boolean type variables should ideally start with “is/has/have”.
**Example:**

`isMedicineAvailable = True;`

## Event handles, callback functions
### Event handlers and callback functions should be prefixed with “on”:
**Example:**

`jQuery('.download').click(onDownloadClick);`

# Braces
### Starting braces should be placed on the same line as the statement, NOT a on new line.
**Example:**

`function sum(a, b) {`

`.....`

`}`

# Indentation
### Since all members are using the same environment, "Tab" should be used.
**Example:**

`if (full)`

`{`

	`url = 'facebook' + url;`

`}`

# Ending statements
### We will strictly use a semi-colon to denote the end of a line/command.
**Example:**

`$myName;`

# Spacing
### Use single white spaces around operators.
**Example:**

`//Good a = b + c;`

`//Bad  a=b+c;`