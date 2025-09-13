# INJECTOR

## Description

Injector is a Go program that merges two binary Go executables into one.

The program works by taking two go binary executable's paths from arguments then creates a wrapper go program that embeds the two files and uses go-memexec package to load them into memory and execute them. It then compiles the new program into binary executable.

The Two programs are merged by wrapping whem in a new binary executable that takes the first two binaries and executes them from memory.

## Instruction

### Install

clone repo:
`git clone https://github.com/JewPasha/injector.git`

for dependencies:
`go mod download`

### Usage
`go run . <bin1> <bin2>`

## BUT FIRST - CREATE 2 BINARIES:

`sh createBin.sh`

To create your own binaries make a .go file and put whatever inside.

Example:
```go
    package main

    import "fmt"

    func main() {
        fmt.Println("01")
    }

Compile:
`go build -o <bin_filename> <go_file>`

Binary output:
```bash
    $ ./bin1.bin
    01
    $ ./hello.bin
    Hello, World!


