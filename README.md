
# C Subset Compiler — Java & ANTLR

A university compiler project developed in Java using ANTLR 4. It processes a simplified subset of the C programming language, performs syntax and semantic analysis, and generates experimental x86 assembly code.

## Technologies

- Java 17
- ANTLR 4.9.3
- Apache Maven
- MASM32-style x86 assembly

## Features

- Lexical and syntax analysis using ANTLR
- Custom grammar for a subset of C
- Parse tree visualization in the console
- Basic semantic analysis using symbol tables
- Error reporting for syntax and semantic issues
- Experimental assembly code generation

## Project Structure

```text
src/
└── main/
    ├── antlr/ru/vsu/cs/
    │   └── CSubset.g4
    └── java/ru/vsu/cs/
        ├── CSubsetCompiler.java
        ├── ASTPrinter.java
        ├── SemanticAnalyzer.java
        ├── CodeGenerator.java
        ├── SymbolTable.java
        └── ...
input.c
pom.xml
```

The ANTLR lexer, parser, and visitor classes are generated automatically during the Maven build.

## Requirements

- JDK 17
- Apache Maven

## Build and Run

Clone the repository and navigate to the project directory.

Compile the project:

```bash
mvn clean package
```

Run the compiler:

```bash
mvn exec:java -Dexec.mainClass=ru.vsu.cs.CSubsetCompiler
```

The compiler reads the `input.c` file located in the project root.

## Example

Example input (`input.c`):

```c
int add(int a, int b) {
    return a + b;
}
```

The compiler prints the parse tree to the console and generates an `output.asm` file.

## Limitations

This is an educational compiler prototype, not a complete implementation of the C language.

Assembly generation is experimental. Although the project successfully produces assembly output, the correctness and executability of that output have not been fully validated.

The project is intended to demonstrate compiler construction concepts rather than provide a production-ready compiler.

## Project Context

Developed as part of university coursework to explore compiler design, grammar definition, parsing, semantic analysis, and code generation.
