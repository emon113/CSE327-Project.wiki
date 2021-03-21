# Naming Conventions

## Variables, functions and methods

### All variables, functions and methods must use lowercase camelCase.

**Example:**

`var salaryOfEmployee;`

`var addressOfManager;`

`var nameOfCustomer;`

`var function totalAmount()`

`{.....}`

`var function totalProfit()`

`{.....}`

## Constants
### Constants must be uppercase with spaces delimited by underscores.

**Example:**

`MAX_ITEM `

`TOTAL `

## Classes, constructors
### Constructor functions and class names must use uppercase CamelCase.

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

# Quotations
### We will stick to single quotations for Javascript and double quotations for HTML.
**Example:**

`jQuery('<div id="my-div" />').appendTo('body');`

# Braces
### Starting braces should be placed on a new line.
**Example:**

`function sum(a, b)`

`{`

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

`var myName;`

# Spacing
### Use single white spaces around operators.
**Example:**

`//Good a = b + c;`

`//Bad  a=b+c;`

***

### Note: We have taken inspiration from [ckan.org](https://docs.ckan.org/en/2.9/contributing/javascript.html).