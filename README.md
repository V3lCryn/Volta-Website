# Volta Programming Language

<p align="center">
    <img src="assets/Volta_Logo.png" alt="Volta Logo" width="180"/>
</p>

<p align="center">
    <strong>A modern compiled programming language written entirely in Rust.</strong>
</p>

<p align="center">
    Designed to explore compiler construction, language design, and systems programming from the ground up.
</p>

---

## Why Volta?

Volta began as a personal challenge.

Rather than simply learning how compilers worked through books or tutorials, I wanted to build one from scratch. Every stage of the compiler—from lexical analysis through to code generation—was designed and implemented to deepen my understanding of programming language design and low-level systems.

Volta is more than a language.

It is an ongoing research and engineering project exploring:

- Compiler architecture
- Language design
- Parsing and syntax analysis
- Semantic analysis
- Code generation
- Performance
- Developer ergonomics
- Systems programming in Rust

---

# Philosophy

Volta follows a few simple principles.

- **Readable**
- **Fast**
- **Predictable**
- **Modern**
- **Designed to teach as much as to compile**

Rather than chasing every language feature imaginable, Volta focuses on understanding *why* languages work the way they do.

---

# Features

Current and planned capabilities include:

- Custom lexer
- Recursive descent parser
- Abstract Syntax Tree (AST)
- Semantic analysis
- Type checking
- Error reporting
- Compiler diagnostics
- Native code generation
- Cross-platform compiler
- Command line tooling
- Package management (planned)
- Standard library (planned)

---

# Compiler Architecture

```
Source Code
      │
      ▼
+-------------+
|    Lexer    |
+-------------+
      │
      ▼
+-------------+
|    Parser   |
+-------------+
      │
      ▼
+-------------+
|     AST     |
+-------------+
      │
      ▼
+---------------------+
| Semantic Analysis   |
+---------------------+
      │
      ▼
+---------------------+
| Code Generation     |
+---------------------+
      │
      ▼
 Executable Output
```

Each stage is implemented independently, making the compiler easier to understand, debug, and extend.

---

# Example

```volta
fn factorial(n: int) -> int {
    if n <= 1 {
        return 1;
    }

    return n * factorial(n - 1);
}

fn main() {
    println(factorial(5));
}
```

---

# Why Rust?

Rust was chosen because it offers:

- Performance
- Memory safety
- Excellent tooling
- Strong type system
- Modern language features
- Zero-cost abstractions

Building a compiler in Rust also provides an excellent opportunity to explore ownership, borrowing, lifetimes, and systems-level architecture.

---

# Lessons Learned

Volta has taught me far more than simply how to write a compiler.

Some of the key areas explored include:

- Designing grammars
- Tokenisation strategies
- Parsing techniques
- Abstract Syntax Trees
- Recursive descent parsing
- Error recovery
- Compiler diagnostics
- Data structures
- Systems architecture
- Rust ownership model
- Software engineering at scale

---

# Roadmap

## Core Language

- [x] Project foundation
- [x] Lexer
- [x] Parser
- [ ] Type checker
- [ ] Optimiser
- [ ] Code generation
- [ ] Standard library

## Tooling

- [ ] Formatter
- [ ] Language Server (LSP)
- [ ] Package manager
- [ ] REPL
- [ ] Documentation generator

## Ecosystem

- [ ] VS Code extension
- [ ] Syntax highlighting
- [ ] Examples repository
- [ ] Testing framework

---

# Motivation

Volta exists because I believe the best way to understand software is to build it.

Compilers sit at the intersection of computer science, software engineering, language design, and systems programming. Building one from scratch has been one of the most rewarding technical projects I've undertaken, continually pushing me to better understand how high-level code becomes machine instructions.

---

# About Me

I'm **Jaspar Schultz**, a software engineer with a passion for:

- Systems programming
- Artificial Intelligence
- Automation
- Reverse engineering
- Cybersecurity
- Compiler design
- Engineering tooling

I enjoy building software that explores how computers work beneath the surface.

---

# Repository

If you enjoy compiler construction, systems programming, or language design, feel free to explore the source code, open issues, or contribute ideas.

Every project begins with curiosity.

Volta is mine.
