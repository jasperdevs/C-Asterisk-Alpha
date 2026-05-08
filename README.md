# C* Compiler — Architecture & Technical Strategy

<img width="212" height="233" alt="Screenshot 2026-05-09 002134" src="https://github.com/user-attachments/assets/ddcd1aef-457f-4c26-beb6-a448e49cef14" />


"The simplicity of Python. The speed of C++. The power of LLVM."

This document is the single source of truth for how the C* compiler is designed, why every decision was made, and how to think about the pipeline. Read it top to bottom before contributing.

Table of Contents

Executive Summary

Proof of Concept: The MNIST Benchmark

High-Level Architecture Overview

The Pipeline — Phase by Phase

4.1 Phase 1: Lexer (Tokenizer)

4.2 Phase 2: Parser

4.3 Phase 3: Abstract Syntax Tree (AST)

4.4 Phase 4: Semantic Analyzer

4.5 Phase 5: Code Generator (LLVM IR via llvmlite)

Tech Stack Deep Dive

5.1 Why Python for the Compiler?

5.2 What is LLVM? (The Plain-English Explanation)

5.3 What is llvmlite and Why Is It Our Magic Key?

Step-by-Step Flow Example: let x = 5

Project File Structure

Glossary

1. Executive Summary

What is C*?

C* (pronounced "C-Star") is a programming language designed around a simple, powerful idea: you should not have to choose between writing code that is easy to read and code that runs fast.

Today, most programmers face this tradeoff constantly. Python is beloved for its clean, readable syntax — but it is slow because it is interpreted at runtime. C++ is blazingly fast because it compiles directly to machine code — but its syntax is notoriously complex, full of manual memory management, pointers, and boilerplate. This tradeoff has existed for decades.

C* eliminates the tradeoff.

C* lets you write code that looks like Python — indented blocks, no semicolons, clear keyword-based declarations — but compiles it down to native machine code that executes at C++ speeds. The user gets the best of both worlds.

Inspiration: The Mojo Language

C* is directly inspired by Mojo, a language developed by Modular Inc. (led by Chris Lattner, the original creator of LLVM and Swift). Mojo's core thesis is identical to ours: use Python-like syntax as the developer-facing surface, while using LLVM as the backend engine to generate optimized native code. Mojo is proof this architecture works at a professional level. C* is our from-scratch exploration of the same idea.

How We Achieve It: Python Frontend + LLVM Backend

Our compiler is built in two logical halves:

The Frontend (written in Python): This is everything we build — the Lexer, Parser, AST, and Semantic Analyzer. The frontend's job is to read C* source code, understand its meaning, validate it, and translate it into a clean, structured representation.

The Backend (LLVM, accessed via llvmlite): This is the industrial-strength compiler infrastructure used by Apple, Google, and countless others. We hand our structured representation to LLVM, which then applies decades of compiler optimization research and spits out native machine code for any target platform (x86, ARM, etc.).

We write the smart front half in Python (fast to develop, easy to read, perfect for collaboration). LLVM handles the hard back half (optimization, machine code generation) for free. This division of labor is not a compromise — it is the standard approach used by production language teams worldwide.

2. Proof of Concept: The MNIST Benchmark

Talk is cheap. To prove that our architecture actually delivers on the promise of C++ level speeds, we built a heavy mathematical stress test: a Single-Layer Perceptron (Artificial Neural Network) trained on the MNIST handwritten digit dataset, written entirely in pure C*.

We didn't use any external libraries—no PyTorch, no NumPy. We wrote the raw linear algebra and calculus (forward pass, Sigmoid activation, gradient descent, backpropagation) from absolute scratch in .cstar.

To establish a baseline, we wrote the exact same raw math in pure Python and raced them. The results were staggering:

Pure Python Training Time: 0.860177 seconds

C* Training Time: 0.045 seconds

Both scripts achieved the exact same 10/10 prediction accuracy, but C* was nearly 20 times faster.

Why? Because Python has to evaluate the math line-by-line inside a virtual machine every single time the training loop runs. Our C* compiler translated the math into a highly optimized Abstract Syntax Tree, handed it to LLVM, and compiled it down to raw CPU instructions once. When the executable ran, the CPU just blasted through the silicon without any translation overhead. This benchmark perfectly validates our entire architectural strategy.

3. High-Level Architecture Overview

Below is the bird's-eye view of the entire compilation pipeline. Every piece of C* source code travels through every one of these stages in order.

┌─────────────────────────────────────────────────────────────────────┐
│                        C* SOURCE CODE                               │
│                    e.g.:  let x = 5 + 3                             │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  Raw text (string)
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    PHASE 1: LEXER (Tokenizer)                       │
│              Breaks raw text into a stream of Tokens                │
│                     [Python — regex / manual]                       │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  List of Token objects
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       PHASE 2: PARSER                               │
│           Reads tokens and builds a tree of grammar rules           │
│               [Python — hand-written Recursive Descent]             │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  Abstract Syntax Tree (AST)
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│               PHASE 3: AST (Data Structure Layer)                   │
│         A hierarchy of Python classes representing the program      │
│                     [Python — custom classes]                       │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  Annotated AST
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  PHASE 4: SEMANTIC ANALYZER                         │
│     Type checking, scope resolution, and meaning validation         │
│                 [Python — tree walking + symbol table]              │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  Validated, type-annotated AST
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                PHASE 5: CODE GENERATOR (llvmlite)                   │
│        Traverses AST and emits LLVM Intermediate Representation     │
│                     [Python — llvmlite library]                     │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  LLVM IR (a text/bitcode file)
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        LLVM BACKEND                                 │
│    Optimization passes → Target-specific Machine Code Generation    │
│               [LLVM's own C++ infrastructure, via llvmlite]         │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  Native binary / executable
                               ▼
                    ┌─────────────────────┐
                    │   MACHINE CODE runs │
                    │   at C++ speed    │
                    └─────────────────────┘


Each phase has one job. Each phase takes a specific input and produces a specific output. This separation of concerns is what makes a compiler maintainable, debuggable, and extensible.

4. The Pipeline — Phase by Phase

4.1 Phase 1: Lexer (Tokenizer)

What Does the Lexer Do?

The Lexer is the compiler's reader. It takes in the raw source code as a plain string of characters and converts it into a flat, ordered list of meaningful chunks called tokens.

Think of it this way: when you read the sentence "The cat sat on the mat", your brain does not process it as individual letters T, h, e,  , c, a, t… You instantly recognize whole words and their grammatical role. The Lexer does the exact same thing for source code — it takes a stream of characters and recognizes meaningful words and symbols.

For example, the source string let x = 5 + 3 is not meaningful character-by-character. But once the Lexer processes it, we get a list of tokens:

Token Type

Value

KEYWORD

let

IDENTIFIER

x

ASSIGN

=

INTEGER

5

PLUS

+

INTEGER

3

EOF

(end of input)

Now the rest of the compiler works with this clean, typed list — never with raw text again.

Input → Output



Detail

Input

Raw C* source code as a Python str

Output

A Python list of Token objects

Technology & Implementation

We implement the Lexer from scratch in Python using standard string iteration and Python's re module (regular expressions) for pattern matching.

The Token class:

from dataclasses import dataclass
from enum import Enum, auto

class TokenType(Enum):
    # Literals
    INTEGER    = auto()
    FLOAT      = auto()
    STRING     = auto()
    # Keywords
    LET        = auto()
    FN         = auto()
    IF         = auto()
    ELSE       = auto()
    WHILE      = auto()
    RETURN     = auto()
    # Identifiers
    IDENTIFIER = auto()
    # Operators
    PLUS       = auto()
    MINUS      = auto()
    STAR       = auto()
    SLASH      = auto()
    ASSIGN     = auto()
    EQ         = auto()   # ==
    LT         = auto()   # <
    GT         = auto()   # >
    # Punctuation
    LPAREN     = auto()
    RPAREN     = auto()
    COLON      = auto()
    NEWLINE    = auto()
    INDENT     = auto()
    DEDENT     = auto()
    EOF        = auto()

@dataclass
class Token:
    type:    TokenType
    value:   str
    line:    int   # For helpful error messages
    column:  int


Special consideration — Indentation:
C* uses Python-style significant indentation (no curly braces). The Lexer must track indent levels and emit INDENT and DEDENT tokens whenever the indentation level increases or decreases. This is a key design decision that requires a stack to track indent levels.

4.2 Phase 2: Parser

What Does the Parser Do?

The Parser is the compiler's grammarian. It takes the flat list of tokens produced by the Lexer and imposes grammatical structure on them, checking that the tokens appear in a legal, meaningful order according to C*'s grammar rules.

If the Lexer is about recognizing words, the Parser is about recognizing sentences. The sentence "Cat the sat" contains valid English words, but it is not grammatically correct. Similarly, = let x 5 contains valid C* tokens, but it is not a valid C* statement. The Parser detects and reports this.

More importantly, the Parser does not just validate — it builds a tree. The output is an Abstract Syntax Tree (AST), a hierarchical data structure where each node represents a syntactic construct in the program.

Parsing Strategy: Recursive Descent

We use a hand-written Recursive Descent Parser. This is the most common technique for hand-built parsers and is exactly what GCC, Clang, and many other production compilers use for their frontends.

The key idea is: every grammar rule in C* becomes a Python method.

Input → Output



Detail

Input

A list[Token] from the Lexer

Output

The root node of an AST (a ProgramNode Python object)

4.3 Phase 3: Abstract Syntax Tree (AST)

What Is the AST?

The Abstract Syntax Tree is not a phase that transforms data — it is the data structure that lives at the heart of the entire compiler. It is the language used by the Parser (to output results), the Semantic Analyzer (to read and annotate), and the Code Generator (to walk and emit code).

The AST is a tree of Python objects where:

Every node represents a syntactic construct (a statement, an expression, a declaration).

The children of a node represent the sub-constructs that make it up.

The tree is abstract — it captures meaning, not exact syntax. Parentheses, commas, and colons from the source code disappear. Only the logical structure remains.

Example: What let x = 5 + 3 Looks Like as an AST

ProgramNode
  └── LetDeclNode (name="x")
        └── BinOpNode (op="+")
              ├── IntLiteralNode (value=5)
              └── IntLiteralNode (value=3)


This tree tells us: "We have a program containing one statement, which declares a variable named x, whose initial value is the result of adding the integer 5 to the integer 3." All the compiler needs to know is captured here.

Technology & Implementation

We implement the entire AST as custom Python classes. We use Python's dataclasses module to reduce boilerplate, and define a common ASTNode base class so that tree-walking code (Visitor pattern) can operate generically.

4.4 Phase 4: Semantic Analyzer

What Does the Semantic Analyzer Do?

The Semantic Analyzer is the compiler's fact-checker. By this point, the Parser has confirmed that the code is grammatically legal. But grammar alone does not guarantee meaning. Consider:

let x = 5
let y = x + "hello"   # Syntactically fine, but semantically broken!


This is perfectly valid syntax (a let declaration with an expression), but it is semantically wrong: you cannot add an integer and a string in C*. The Semantic Analyzer catches exactly these kinds of errors.

Its responsibilities are:

Scope Resolution: When the code says x, what declaration does that x refer to? Is it even defined at all? The Semantic Analyzer builds and maintains a Symbol Table.

Type Checking: For every expression, determine what type it produces. For every operation, verify the types of its operands are compatible.

Type Inference: When a type annotation is absent (e.g., let x = 5), the Semantic Analyzer infers the type (int) from the value expression and writes it back into the AST node.

Annotation: It annotates AST nodes with type information so the Code Generator can emit correctly-typed LLVM IR without doing any type reasoning itself.

Input → Output



Detail

Input

The root ProgramNode of the AST

Output

The same AST, but with type fields filled in + a populated Symbol Table.

4.5 Phase 5: Code Generator (LLVM IR via llvmlite)

What Does the Code Generator Do?

The Code Generator is the compiler's translator — and it is the most exciting part of the project. It walks the fully-annotated, type-checked AST one final time and emits LLVM Intermediate Representation (LLVM IR): a low-level, strongly-typed, platform-independent assembly language that LLVM understands.

Once we hand our IR to LLVM, LLVM takes over completely. It:

Runs powerful optimization passes (dead code elimination, constant folding, loop unrolling, inlining).

Selects target-specific machine instructions for whatever CPU architecture we're compiling for (x86-64, ARM, RISC-V, etc.).

Outputs a native binary executable that runs at full hardware speed.

We never have to write a single line of assembly. LLVM does all of that for us.

What is LLVM IR?

LLVM IR looks like a readable, typed assembly language. Here is what the IR for let x = 5 + 3 looks like:

define i32 @main() {
entry:
  %x = add i32 5, 3     ; x = 5 + 3 → computed as 8
  ret i32 0
}


IR is strongly typed (i32 = 32-bit integer), uses SSA form (Static Single Assignment — every variable is assigned exactly once), and is platform-neutral.

Input → Output



Detail

Input

The annotated, type-checked ProgramNode AST

Output

LLVM IR module (accessible as a string or bitcode file via llvmlite)

5. Tech Stack Deep Dive

5.1 Why Python for the Compiler?

This might seem counterintuitive at first — we're building a fast language, in a slow language? Here's why this is actually the right call:

1. Development Speed. Python lets us write expressive, readable code faster than any other language. A Lexer in Python is 150 lines. In C++, it might be 500. Time-to-working-compiler is our primary constraint.

2. The Performance Is In LLVM, Not Our Compiler. The C* compiler (the tool that translates source code) only runs once when you compile your program. It can take a few hundred milliseconds — that is completely acceptable. The program it produces runs at C++ speed, because LLVM generates native machine code. The compiler's speed doesn't matter. The compiled program's speed does.

3. Python Is Excellent at String Processing and Trees. Parsing is fundamentally about string manipulation and tree construction. Python's dynamic typing, dataclasses, and duck-typing make building and traversing AST node trees feel natural and elegant.

4. The Entire Toolchain Integrates Beautifully. llvmlite is a first-class Python library. There's no FFI pain, no language boundary to cross. We write the whole pipeline — from character 1 to native binary — in pure Python.

5.2 What is LLVM? (The Plain-English Explanation)

Imagine you want to build a new programming language. You design the syntax, build the frontend, and now you need to make it fast. That means you need to:

Convert your code to machine instructions specific to Intel/AMD CPUs

Do the same for ARM CPUs (iPhones, Apple Silicon Macs, Raspberry Pis)

Apply dozens of complex mathematical optimizations

Do all of this correctly for every platform, every OS, every CPU variant

That would take a team of specialists years to build correctly. LLVM is that work, already done and freely available.

LLVM (Low Level Virtual Machine) is an open-source compiler infrastructure project. It is a collection of reusable compiler components that any language can use as a backend. At its core, it defines a universal intermediate language called LLVM IR, and then provides the machinery to optimize it and compile it to native machine code.

Today it is the backbone of Clang, Swift, Rust, Zig, and dozens more.

We get all of LLVM's optimizations for free, just by targeting IR. When we emit add i32 5, 3, LLVM's constant folding pass will replace it with the constant 8 before the code even reaches the CPU. We don't write that optimization — we inherit it.

5.3 What is llvmlite and Why Is It Our Magic Key?

LLVM is written in C++. To use it from Python, we need a bridge. That bridge is llvmlite.

llvmlite is a lightweight Python binding to LLVM, developed and maintained by the Numba project. It exposes just enough of LLVM's API to construct LLVM IR programmatically using Python objects, parse IR text, run optimizations, and compile IR to native object code.

llvmlite hits the sweet spot: it gives us a Pythonic API that maps cleanly onto LLVM concepts, with enough coverage to build a full compiler without needing to touch C++.

6. Step-by-Step Flow Example: let x = 5

Let's trace a single C* statement — let x = 5 — through every phase of our compiler from start to finish.

Step 0: The Source Code
"let x = 5\n"

Step 1: Lexer Output

[ Token(LET, 'let'), Token(IDENTIFIER, 'x'), Token(ASSIGN, '='), Token(INTEGER, '5'), Token(NEWLINE, '\n') ]


Step 2: Parser Output (AST)

ProgramNode
  └── LetDeclNode
        ├── name: "x"
        ├── inferred_type: None   ← not yet filled in
        └── value: IntLiteralNode(value=5)


Step 3 & 4: Semantic Analyzer Output
Walks the AST, infers 5 is an int, and updates the tree.

ProgramNode
  └── LetDeclNode
        ├── name: "x"
        ├── inferred_type: "int"   ← ✅ now filled in
        └── value: IntLiteralNode(value=5)


Step 5: Code Generator Output

define i32 @main() {
entry:
  %x = alloca i32
  store i32 5, i32* %x
  ret i32 0
}


Step 6: LLVM Optimization + Machine Code
LLVM realizes %x is never used, deletes the variable entirely, and emits perfect assembly:

main:
  xor  eax, eax   ; return 0
  ret


7. Project File Structure

We propose the following directory structure for the repository:

cstar/
│
├── README.md                  ← Project overview
├── COMPILER_ARCHITECTURE.md   ← This document
│
├── cstar/                     ← Main compiler package
│   ├── __init__.py
│   ├── token.py               ← TokenType enum + Token dataclass
│   ├── lexer.py               ← Lexer class
│   ├── ast_nodes.py           ← All AST node dataclasses + ASTVisitor base
│   ├── parser.py              ← Parser class (recursive descent)
│   ├── semantic.py            ← SemanticAnalyzer class + SymbolTable
│   ├── codegen.py             ← CodeGenerator class (llvmlite)
│   └── compiler.py            ← Top-level pipeline: ties all phases together
│
├── examples/                  ← Sample C* programs
│   ├── mnist_project/         ← The Neural Network Benchmark
│   ├── hello.cstar
│   └── sorting.cstar
│
├── tests/                     ← Unit tests
│
├── docs/
│   └── CSTAR_LANGUAGE_SPEC.md ← C* language reference (syntax, types, keywords)
│
└── requirements.txt           ← llvmlite (and any other deps)


8. Glossary

Term

Definition

Token

A single meaningful unit of source code (a keyword, identifier, operator, literal). The output of the Lexer.

AST (Abstract Syntax Tree)

A tree of Python objects representing the grammatical structure of a program. The central data structure of the compiler.

Lexer / Tokenizer

The compiler phase that converts raw source text into a list of tokens.

Parser

The compiler phase that converts a list of tokens into an AST.

Semantic Analyzer

The compiler phase that validates the AST for type correctness and scope validity.

Code Generator

The compiler phase that converts the AST into LLVM IR.

LLVM IR

A platform-neutral, strongly-typed intermediate language that LLVM can optimize and compile to machine code.

llvmlite

A Python library that provides bindings to LLVM, allowing us to construct and compile LLVM IR from Python.

LLVM

An open-source compiler infrastructure. It takes LLVM IR and produces optimized native machine code.

Symbol Table

A data structure used by the Semantic Analyzer to track variable names, their types, and their scope.

Recursive Descent

A top-down parsing strategy where each grammar rule maps to a function that calls other functions for sub-rules.

SSA (Static Single Assignment)

A property of LLVM IR where each variable is assigned exactly once. This simplifies optimization.

Visitor Pattern

A design pattern where an operation on a tree is defined externally in a Visitor object, rather than inside the node classes.

INDENT / DEDENT

Special tokens emitted by the Lexer when the indentation level of the source code increases or decreases.

Document maintained by the C* Development Team.
Questions? Open an issue on GitHub or join the discussion.
