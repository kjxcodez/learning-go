# Go Lang

Go is a programming language - developed at google - designed for building fast, reliable and scalable systems

It’s a compiled, statically typed language - meaning code goes through compilation process and spits the executable .exe file that can run on any machine

## Packages

Every go program is made up of packages - programs start running in package main

```go copy
package main

import (
    "fmt"
    "math/rand"
)

func main() {
    fmt.Println("Hello world")
}
```

This program is using the packages with import paths "fmt" and `math/rand`.

By convention, the package name is the same as the last element of the import path.

For instance, the `math/rand` package comprises files that begin with the statement `package rand`.

## What is FMT package?

The fmt package stands for format. It provides functions for formatted input and output, similar to printf and scanf in C.

Mostly used for printing values to the console.

## Some of the commonly used functions:

- `fmt.Println()` – prints values followed by a newline
- `fmt.Print()` – prints without adding a newline
- `fmt.Printf()` – allows formatted printing using verbs like `%d`, `%s`, `%v` etc.

### Example

```go copy
package main

import "fmt"

func main() {
    name := "Go"
    version := 1.23
    fmt.Println("Hello,", name)
    fmt.Printf("%s version %.2f\n", name, version)
}
```

### Output

```bash
Hello, Go
Go version 1.23
```


## Imports

```go copy
package main

import (
    "fmt"
    "math/rand"
)

func main() {
    fmt.Println("Hello world")
}
```

In this code - the imports are grouped in `()` - these are called factored statements.

We can also write it like -

```go copy
import "fmt"
import "math"
```

But it is good style to use the factored import statement.

## Exported Names

In GO, a name is exported if it begins with a capital letter.

For example, `Println` is an exported name, as is `Pi`, which is exported from the `math` package.

When importing a package, you can refer only to its exported names. Any "unexported" names are not accessible from outside the package.

## Functions

A function can take zero or more arguments.
