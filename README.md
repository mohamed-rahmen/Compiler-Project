# Jack Compiler

A compiler implemented in Java as part of the
Nand2Tetris course at the Hebrew University of Jerusalem.

The compiler translates high-level Jack source code
into virtual machine (VM) instructions.

## Key Features

- Lexical analysis and tokenization
- Syntax analysis and parsing
- Symbol table and variable scope management
- Virtual machine code generation
- Modular, object-oriented architecture

## Architecture

| Component | Responsibility |
|---|---|
| JackCompiler | Compilation entry point |
| JackTokenizer | Lexical analysis |
| CompilationEngineVM | Parsing and compilation |
| SymbolTable | Symbol and scope management |
| VMWriter | VM instruction generation |

## Technologies & Concepts

- Java
- Object-Oriented Programming
- Compiler Construction
- Recursive Descent Parsing
- Data Structures
- Software Design

## My Contribution

Developed collaboratively as an academic project,
with my contribution focused on parser implementation
and syntax analysis.

## Academic Context

Nand2Tetris — The Hebrew University of Jerusalem.

## Build & Run

### Requirements

- Java Development Kit (JDK)

### Compile

```bash
javac -encoding ISO-8859-1 *.java
```

### Run

```bash
java JackCompiler Main.jack
```

The compiler accepts a Jack source file or a directory
containing Jack files and generates corresponding .vm files.

## Example

### Input — Main.jack

```java
class Main {
    function int add(int a, int b) {
        return a + b;
    }
}
```

### Output — Main.vm

```
function Main.add 0
push argument 0
push argument 1
add
return
```
