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

## Some of the commonly used functions

- `fmt.Println()` – prints values followed by a newline
- `fmt.Print()` – prints without adding a newline
- `fmt.Printf()` – allows formatted printing using verbs like `%d`, `%s`, `%v` etc.

Example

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

Output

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

## Variable and types in GO

Variables in Go are used to store values, and every variable has a type. Go is statically typed, which means the type of a variable is known at compile time.

- Variables can be declared in few ways:

    ```go copy
    var x int
    x = 10
    ```

- In a single line -

    ```go copy
    var y int = 20
    ```

- Go can also infer the type if variable is initialized immediately:

    ```go copy
    var z = 30 // inferred as int
    ```

- The most common and concise way is using the short declaration syntax with `:=`

    ```go copy
    a := "Hello Go"
    b := 3.14
    c := true
    ```

    > `:=` can only be used inside functions, not at the package level.


## Basic Data Types

Go provides a few simple, well-defined data types:

| Type                                          | Description                                        | Example         |
| --------------------------------------------- | -------------------------------------------------- | --------------- |
| `int`, `int8`, `int16`, `int32`, `int64`      | Signed integers                                    | `42`            |
| `uint`, `uint8`, `uint16`, `uint32`, `uint64` | Unsigned integers                                  | `255`           |
| `float32`, `float64`                          | Floating-point numbers                             | `3.14`          |
| `string`                                      | Text data                                          | `"Go is fun"`   |
| `bool`                                        | Boolean                                            | `true`, `false` |
| `byte`                                        | Alias for `uint8`                                  | `'A'`           |
| `rune`                                        | Alias for `int32`, represents a Unicode code point | `'😎'`          |

Example

```go copy
package main

import "fmt"

func main() {
    name := "Alice"
    age := 25
    height := 5.6
    isStudent := true

    fmt.Printf("Name: %s, Age: %d, Height: %.1f, Student: %t\n", name, age, height, isStudent)
}
```

> Notice that the type comes after the variable name. Now why does that happen? Read this article from go to [see more details](https://go.dev/blog/declaration-syntax)

## Functions

A function is a block of code that performs a specific task. In Go, every function starts with the keyword `func`.

Functions can take zero or more arguments and can return one or more values.

Example

```go copy
package main

import "fmt"

func add(a int, b int) int {
    return a + b
}

func main() {
    sum := add(5, 3)
    fmt.Println("Sum:", sum)
}
```

When multiple parameters share the same type, the declaration can be shortened:

```go copy
func multiply(a, b int) int {
    return a * b
}
```

> When two or more consecutive named function parameters share a type, you can omit the type from all but the last.

