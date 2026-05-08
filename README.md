# C* Compiler — Architecture & Technical Strategy

<img width="212" height="233" alt="Screenshot 2026-05-09 002134" src="https://github.com/user-attachments/assets/ddcd1aef-457f-4c26-beb6-a448e49cef14" />





> **"The simplicity of Python. The speed of C++. The power of LLVM."**
>
> *This document is the single source of truth for how the C\* compiler is designed, why every decision was made, and how every team member should think about their piece of the pipeline. Read it top to bottom before writing a single line of code.*

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [High-Level Architecture Overview](#2-high-level-architecture-overview)
3. [The Pipeline — Phase by Phase](#3-the-pipeline--phase-by-phase)
   - 3.1 [Phase 1: Lexer (Tokenizer)](#31-phase-1-lexer-tokenizer)
   - 3.2 [Phase 2: Parser](#32-phase-2-parser)
   - 3.3 [Phase 3: Abstract Syntax Tree (AST)](#33-phase-3-abstract-syntax-tree-ast)
   - 3.4 [Phase 4: Semantic Analyzer](#34-phase-4-semantic-analyzer)
   - 3.5 [Phase 5: Code Generator (LLVM IR via llvmlite)](#35-phase-5-code-generator-llvm-ir-via-llvmlite)
4. [Tech Stack Deep Dive](#4-tech-stack-deep-dive)
   - 4.1 [Why Python for the Compiler?](#41-why-python-for-the-compiler)
   - 4.2 [What is LLVM? (The Plain-English Explanation)](#42-what-is-llvm-the-plain-english-explanation)
   - 4.3 [What is llvmlite and Why Is It Our Magic Key?](#43-what-is-llvmlite-and-why-is-it-our-magic-key)
5. [Step-by-Step Flow Example: `let x = 5`](#5-step-by-step-flow-example-let-x--5)
6. [Project File Structure](#6-project-file-structure)
7. [Team Responsibilities & Ownership](#7-team-responsibilities--ownership)
8. [Glossary](#8-glossary)

---

## 1. Executive Summary

### What is C\*?

C\* (pronounced **"C-Star"**) is a programming language designed around a simple, powerful idea: **you should not have to choose between writing code that is easy to read and code that runs fast**.

Today, most programmers face this tradeoff constantly. Python is beloved for its clean, readable syntax — but it is slow because it is interpreted at runtime. C++ is blazingly fast because it compiles directly to machine code — but its syntax is notoriously complex, full of manual memory management, pointers, and boilerplate. This tradeoff has existed for decades.

**C\* eliminates the tradeoff.**

C\* lets you write code that *looks* like Python — indented blocks, no semicolons, clear keyword-based declarations — but compiles it down to native machine code that executes at C++ speeds. The user gets the best of both worlds.

### Inspiration: The Mojo Language

C\* is directly inspired by **Mojo**, a language developed by Modular Inc. (led by Chris Lattner, the original creator of LLVM and Swift). Mojo's core thesis is identical to ours: use Python-like syntax as the developer-facing surface, while using LLVM as the backend engine to generate optimized native code. Mojo is proof this architecture works at a professional level. C\* is our university-scale exploration of the same idea.

### How We Achieve It: Python Frontend + LLVM Backend

Our compiler is built in **two logical halves**:

**The Frontend (written in Python):** This is everything we build — the Lexer, Parser, AST, and Semantic Analyzer. The frontend's job is to read C\* source code, understand its meaning, validate it, and translate it into a clean, structured representation.

**The Backend (LLVM, accessed via `llvmlite`):** This is the industrial-strength compiler infrastructure used by Apple, Google, and countless others. We hand our structured representation to LLVM, which then applies decades of compiler optimization research and spits out native machine code for any target platform (x86, ARM, etc.).

We write the *smart front half* in Python (fast to develop, easy to read, perfect for a team project). LLVM handles the *hard back half* (optimization, machine code generation) for free. This division of labor is not a compromise — it is the standard approach used by production language teams worldwide.

---

## 2. High-Level Architecture Overview

Below is the bird's-eye view of the entire compilation pipeline. Every piece of C\* source code travels through every one of these stages in order.

```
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
                    │   at C++ speed  ⚡  │
                    └─────────────────────┘
```

Each phase has **one job**. Each phase takes a specific input and produces a specific output. This separation of concerns is what makes a compiler maintainable, debuggable, and extensible.

---

## 3. The Pipeline — Phase by Phase

---

### 3.1 Phase 1: Lexer (Tokenizer)

#### What Does the Lexer Do?

The Lexer is the compiler's *reader*. It takes in the raw source code as a plain string of characters and converts it into a flat, ordered list of meaningful chunks called **tokens**.

Think of it this way: when you read the sentence *"The cat sat on the mat"*, your brain does not process it as individual letters `T`, `h`, `e`, ` `, `c`, `a`, `t`… You instantly recognize whole words and their grammatical role. The Lexer does the exact same thing for source code — it takes a stream of characters and recognizes meaningful words and symbols.

For example, the source string `let x = 5 + 3` is not meaningful character-by-character. But once the Lexer processes it, we get a list of tokens:

| Token Type | Value |
|---|---|
| `KEYWORD` | `let` |
| `IDENTIFIER` | `x` |
| `ASSIGN` | `=` |
| `INTEGER` | `5` |
| `PLUS` | `+` |
| `INTEGER` | `3` |
| `EOF` | (end of input) |

Now the rest of the compiler works with this clean, typed list — never with raw text again.

#### Input → Output

| | Detail |
|---|---|
| **Input** | Raw C\* source code as a Python `str` |
| **Output** | A Python `list` of `Token` objects |

#### Technology & Implementation

We implement the Lexer **from scratch in Python** using standard string iteration and Python's `re` module (regular expressions) for pattern matching.

**The `Token` class:**
```python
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
```

**The `Lexer` class (skeleton):**
```python
class Lexer:
    def __init__(self, source: str):
        self.source = source
        self.pos = 0
        self.line = 1
        self.column = 1
        self.tokens = []

    def tokenize(self) -> list[Token]:
        while self.pos < len(self.source):
            self._skip_whitespace_and_comments()
            if self.pos >= len(self.source):
                break
            char = self.source[self.pos]

            if char.isdigit():
                self._read_number()
            elif char.isalpha() or char == '_':
                self._read_identifier_or_keyword()
            elif char == '"':
                self._read_string()
            elif char == '+':
                self._emit(TokenType.PLUS, '+')
            # ... handle all other characters ...
        
        self.tokens.append(Token(TokenType.EOF, '', self.line, self.column))
        return self.tokens
```

**Special consideration — Indentation:**
C\* uses Python-style significant indentation (no curly braces). The Lexer must track indent levels and emit `INDENT` and `DEDENT` tokens whenever the indentation level increases or decreases. This is a key design decision that requires a stack to track indent levels, similar to how CPython's own tokenizer works.

---

### 3.2 Phase 2: Parser

#### What Does the Parser Do?

The Parser is the compiler's *grammarian*. It takes the flat list of tokens produced by the Lexer and imposes **grammatical structure** on them, checking that the tokens appear in a legal, meaningful order according to C\*'s grammar rules.

If the Lexer is about recognizing words, the Parser is about recognizing sentences. The sentence "Cat the sat" contains valid English words, but it is not grammatically correct. Similarly, `= let x 5` contains valid C\* tokens, but it is not a valid C\* statement. The Parser detects and reports this.

More importantly, the Parser does not just validate — it **builds a tree**. The output is an Abstract Syntax Tree (AST), a hierarchical data structure where each node represents a syntactic construct in the program (a variable declaration, a function call, a binary operation, etc.). This tree is the primary data structure that all subsequent phases work with.

#### Parsing Strategy: Recursive Descent

We use a **hand-written Recursive Descent Parser**. This is the most common technique for hand-built parsers and is exactly what GCC, Clang, and many other production compilers use for their frontends.

The key idea is: **every grammar rule in C\* becomes a Python method**. The grammar for C\* can be expressed as:

```
program         → statement*
statement       → let_decl | fn_decl | if_stmt | while_stmt | return_stmt | expr_stmt
let_decl        → "let" IDENTIFIER (":" type)? "=" expression
fn_decl         → "fn" IDENTIFIER "(" params? ")" (":" type)? ":" block
if_stmt         → "if" expression ":" block ("else" ":" block)?
expression      → comparison
comparison      → term (("==" | "<" | ">") term)*
term            → factor (("+" | "-") factor)*
factor          → unary (("*" | "/") unary)*
unary           → "-" unary | primary
primary         → INTEGER | FLOAT | STRING | IDENTIFIER | "(" expression ")"
```

Each rule above maps directly to a `parse_<rule>()` method in our `Parser` class.

#### Input → Output

| | Detail |
|---|---|
| **Input** | A `list[Token]` from the Lexer |
| **Output** | The root node of an AST (a `ProgramNode` Python object) |

#### Technology & Implementation

```python
class Parser:
    def __init__(self, tokens: list[Token]):
        self.tokens = tokens
        self.pos = 0

    def current(self) -> Token:
        return self.tokens[self.pos]

    def consume(self, expected_type: TokenType) -> Token:
        tok = self.current()
        if tok.type != expected_type:
            raise SyntaxError(
                f"Line {tok.line}: Expected {expected_type}, got {tok.type} ('{tok.value}')"
            )
        self.pos += 1
        return tok

    def parse_program(self) -> 'ProgramNode':
        statements = []
        while self.current().type != TokenType.EOF:
            statements.append(self.parse_statement())
        return ProgramNode(statements)

    def parse_let_decl(self) -> 'LetDeclNode':
        self.consume(TokenType.LET)
        name = self.consume(TokenType.IDENTIFIER).value
        type_annotation = None
        if self.current().type == TokenType.COLON:
            self.consume(TokenType.COLON)
            type_annotation = self.parse_type()
        self.consume(TokenType.ASSIGN)
        value = self.parse_expression()
        return LetDeclNode(name=name, type_annotation=type_annotation, value=value)

    def parse_expression(self) -> 'ExprNode':
        return self.parse_term()  # Entry point into expression grammar

    def parse_term(self) -> 'ExprNode':
        left = self.parse_factor()
        while self.current().type in (TokenType.PLUS, TokenType.MINUS):
            op = self.consume(self.current().type).value
            right = self.parse_factor()
            left = BinOpNode(op=op, left=left, right=right)
        return left
    
    # ... and so on for every grammar rule
```

**Error recovery:** The Parser should not stop at the first error. We implement a basic *synchronization* strategy — when a syntax error is found, we log it and skip tokens until we find a safe point to resume parsing (e.g., the start of a new statement). This allows us to report multiple errors in one pass.

---

### 3.3 Phase 3: Abstract Syntax Tree (AST)

#### What Is the AST?

The **Abstract Syntax Tree** is not a phase that transforms data — it is the **data structure** that lives at the heart of the entire compiler. It is the language used by the Parser (to output results), the Semantic Analyzer (to read and annotate), and the Code Generator (to walk and emit code).

The AST is a tree of Python objects where:
- Every **node** represents a syntactic construct (a statement, an expression, a declaration).
- The **children** of a node represent the sub-constructs that make it up.
- The tree is **abstract** — it captures meaning, not exact syntax. Parentheses, commas, and colons from the source code disappear. Only the logical structure remains.

#### Example: What `let x = 5 + 3` Looks Like as an AST

```
ProgramNode
  └── LetDeclNode (name="x")
        └── BinOpNode (op="+")
              ├── IntLiteralNode (value=5)
              └── IntLiteralNode (value=3)
```

This tree tells us: *"We have a program containing one statement, which declares a variable named `x`, whose initial value is the result of adding the integer 5 to the integer 3."* All the compiler needs to know is captured here.

#### Technology & Implementation

We implement the entire AST as **custom Python classes**. We use Python's `dataclasses` module to reduce boilerplate, and define a common `ASTNode` base class so that tree-walking code (Visitor pattern) can operate generically.

```python
from dataclasses import dataclass, field
from typing import Optional, List

# ─── Base Class ───────────────────────────────────────────────────────────────

class ASTNode:
    """Base class for all AST nodes. Supports the Visitor pattern."""
    def accept(self, visitor: 'ASTVisitor'):
        method_name = f'visit_{type(self).__name__}'
        visit_method = getattr(visitor, method_name, visitor.generic_visit)
        return visit_method(self)

# ─── Program ──────────────────────────────────────────────────────────────────

@dataclass
class ProgramNode(ASTNode):
    body: List[ASTNode]

# ─── Statements ───────────────────────────────────────────────────────────────

@dataclass
class LetDeclNode(ASTNode):
    name:            str
    value:           ASTNode
    type_annotation: Optional[str] = None
    inferred_type:   Optional[str] = None  # Filled in by Semantic Analyzer

@dataclass
class FnDeclNode(ASTNode):
    name:        str
    params:      List[tuple[str, str]]  # [(param_name, type_name), ...]
    return_type: Optional[str]
    body:        List[ASTNode]

@dataclass
class ReturnNode(ASTNode):
    value: Optional[ASTNode]

@dataclass
class IfNode(ASTNode):
    condition:   ASTNode
    then_body:   List[ASTNode]
    else_body:   Optional[List[ASTNode]]

@dataclass
class WhileNode(ASTNode):
    condition: ASTNode
    body:      List[ASTNode]

# ─── Expressions ──────────────────────────────────────────────────────────────

@dataclass
class BinOpNode(ASTNode):
    op:           str        # "+", "-", "*", "/", "==", "<", ">"
    left:         ASTNode
    right:        ASTNode
    result_type:  Optional[str] = None  # Filled in by Semantic Analyzer

@dataclass
class UnaryOpNode(ASTNode):
    op:      str             # "-"
    operand: ASTNode

@dataclass
class IdentifierNode(ASTNode):
    name:          str
    resolved_type: Optional[str] = None  # Filled in by Semantic Analyzer

@dataclass
class FnCallNode(ASTNode):
    name: str
    args: List[ASTNode]

# ─── Literals ─────────────────────────────────────────────────────────────────

@dataclass
class IntLiteralNode(ASTNode):
    value: int

@dataclass
class FloatLiteralNode(ASTNode):
    value: float

@dataclass
class StringLiteralNode(ASTNode):
    value: str
```

**The Visitor Pattern:**
All later phases (Semantic Analyzer and Code Generator) traverse the AST using the **Visitor pattern** — a clean way to add new operations to a tree without modifying the node classes themselves. Each visitor defines a `visit_<NodeType>` method for every node type it cares about.

```python
class ASTVisitor:
    def generic_visit(self, node: ASTNode):
        raise NotImplementedError(f"No visitor defined for {type(node).__name__}")
```

---

### 3.4 Phase 4: Semantic Analyzer

#### What Does the Semantic Analyzer Do?

The Semantic Analyzer is the compiler's *fact-checker*. By this point, the Parser has confirmed that the code is *grammatically* legal. But grammar alone does not guarantee meaning. Consider:

```python
let x = 5
let y = x + "hello"   # Syntactically fine, but semantically broken!
```

This is perfectly valid *syntax* (a let declaration with an expression), but it is semantically wrong: you cannot add an integer and a string in C\*. The Semantic Analyzer catches exactly these kinds of errors.

Its responsibilities are:

1. **Scope Resolution:** When the code says `x`, what declaration does that `x` refer to? Is it even defined at all? The Semantic Analyzer builds and maintains a **Symbol Table** — a dictionary mapping variable names to their types and scope — to answer these questions.

2. **Type Checking:** For every expression, determine what type it produces. For every operation, verify the types of its operands are compatible. For every function call, verify the argument count and types match the function's signature.

3. **Type Inference:** C\* supports optional type annotations. When a type annotation is absent (e.g., `let x = 5`), the Semantic Analyzer *infers* the type (`int`) from the value expression and writes it back into the AST node (`LetDeclNode.inferred_type = "int"`).

4. **Annotation:** It annotates AST nodes with type information (filling in the `inferred_type`, `resolved_type`, `result_type` fields we left on the dataclasses above) so the Code Generator can emit correctly-typed LLVM IR without doing any type reasoning itself.

#### Input → Output

| | Detail |
|---|---|
| **Input** | The root `ProgramNode` of the AST |
| **Output** | The same AST, but with type fields filled in + a populated Symbol Table. Errors are raised if type violations are found. |

#### Technology & Implementation

The Semantic Analyzer is a **tree-walking Visitor** written in Python.

```python
class SymbolTable:
    """A scoped symbol table. Each function/block creates a new scope."""
    def __init__(self, parent: Optional['SymbolTable'] = None):
        self.symbols: dict[str, str] = {}   # name → type string
        self.parent = parent

    def define(self, name: str, type_str: str):
        if name in self.symbols:
            raise SemanticError(f"Variable '{name}' already defined in this scope.")
        self.symbols[name] = type_str

    def lookup(self, name: str) -> str:
        if name in self.symbols:
            return self.symbols[name]
        if self.parent:
            return self.parent.lookup(name)
        raise SemanticError(f"Undefined variable: '{name}'")


class SemanticAnalyzer(ASTVisitor):
    def __init__(self):
        self.scope = SymbolTable()  # Global scope

    def visit_ProgramNode(self, node: ProgramNode):
        for stmt in node.body:
            stmt.accept(self)

    def visit_LetDeclNode(self, node: LetDeclNode):
        # 1. Determine the type of the value expression
        value_type = node.value.accept(self)  # Returns a type string

        # 2. If annotated, check annotation matches inferred type
        if node.type_annotation and node.type_annotation != value_type:
            raise SemanticError(
                f"Type mismatch: variable '{node.name}' declared as "
                f"'{node.type_annotation}' but assigned '{value_type}'"
            )

        # 3. Store the resolved type on the node and in the symbol table
        node.inferred_type = value_type
        self.scope.define(node.name, value_type)
        return value_type

    def visit_BinOpNode(self, node: BinOpNode) -> str:
        left_type  = node.left.accept(self)
        right_type = node.right.accept(self)

        # Type compatibility rules
        if left_type == right_type and left_type in ('int', 'float'):
            node.result_type = left_type
            return left_type
        if {left_type, right_type} == {'int', 'float'}:
            node.result_type = 'float'  # Implicit widening
            return 'float'
        raise SemanticError(
            f"Incompatible types for '{node.op}': '{left_type}' and '{right_type}'"
        )

    def visit_IntLiteralNode(self, node: IntLiteralNode) -> str:
        return 'int'

    def visit_FloatLiteralNode(self, node: FloatLiteralNode) -> str:
        return 'float'

    def visit_IdentifierNode(self, node: IdentifierNode) -> str:
        resolved = self.scope.lookup(node.name)
        node.resolved_type = resolved
        return resolved

    # ... methods for FnDeclNode, IfNode, WhileNode, FnCallNode, etc.
```

---

### 3.5 Phase 5: Code Generator (LLVM IR via llvmlite)

#### What Does the Code Generator Do?

The Code Generator is the compiler's *translator* — and it is the most exciting part of the project. It walks the fully-annotated, type-checked AST one final time and **emits LLVM Intermediate Representation (LLVM IR)**: a low-level, strongly-typed, platform-independent assembly language that LLVM understands.

Once we hand our IR to LLVM, LLVM takes over completely. It:
1. Runs powerful **optimization passes** (dead code elimination, constant folding, loop unrolling, inlining, and hundreds more).
2. **Selects target-specific machine instructions** for whatever CPU architecture we're compiling for (x86-64, ARM, RISC-V, etc.).
3. Outputs a **native binary executable** that runs at full hardware speed.

We never have to write a single line of assembly. LLVM does all of that for us.

#### What is LLVM IR?

LLVM IR (Intermediate Representation) looks like a readable, typed assembly language. Here is what the IR for `let x = 5 + 3` looks like:

```llvm
define i32 @main() {
entry:
  %x = add i32 5, 3     ; x = 5 + 3 → computed as 8
  ret i32 0
}
```

IR is **strongly typed** (`i32` = 32-bit integer), uses **SSA form** (Static Single Assignment — every variable is assigned exactly once), and is **platform-neutral** (LLVM knows how to compile this for any CPU).

#### Input → Output

| | Detail |
|---|---|
| **Input** | The annotated, type-checked `ProgramNode` AST |
| **Output** | LLVM IR module (accessible as a string or bitcode file via `llvmlite`) |

#### Technology & Implementation

We use **`llvmlite`** — a Python binding to the LLVM C API — to construct IR programmatically. Instead of writing IR text by hand, `llvmlite` provides Python objects that correspond to LLVM concepts (modules, functions, basic blocks, instructions).

```python
from llvmlite import ir, binding

# Map C* type names → llvmlite IR types
CSTAR_TYPE_MAP = {
    'int':   ir.IntType(32),
    'float': ir.DoubleType(),
    'bool':  ir.IntType(1),
    'void':  ir.VoidType(),
}

class CodeGenerator(ASTVisitor):
    def __init__(self):
        # The Module is the top-level LLVM container (= one compiled file)
        self.module   = ir.Module(name="cstar_module")
        self.builder  = None   # IRBuilder — we use this to emit instructions
        self.func     = None   # The current function being compiled
        self.env      = {}     # name → llvmlite alloca pointer (local variable slots)

    def compile(self, node: ProgramNode) -> ir.Module:
        node.accept(self)
        return self.module

    def visit_FnDeclNode(self, node: FnDeclNode):
        # 1. Construct the LLVM function type
        ret_type    = CSTAR_TYPE_MAP[node.return_type or 'void']
        param_types = [CSTAR_TYPE_MAP[p[1]] for p in node.params]
        fn_type     = ir.FunctionType(ret_type, param_types)

        # 2. Create the function inside the module
        self.func = ir.Function(self.module, fn_type, name=node.name)

        # 3. Create the entry basic block and an IRBuilder for it
        entry_block  = self.func.append_basic_block('entry')
        self.builder = ir.IRBuilder(entry_block)
        self.env     = {}

        # 4. Allocate stack slots for parameters
        for i, (param_name, param_type_str) in enumerate(node.params):
            llvm_type = CSTAR_TYPE_MAP[param_type_str]
            alloca    = self.builder.alloca(llvm_type, name=param_name)
            self.builder.store(self.func.args[i], alloca)
            self.env[param_name] = alloca

        # 5. Compile the body
        for stmt in node.body:
            stmt.accept(self)

    def visit_LetDeclNode(self, node: LetDeclNode):
        # Allocate a stack slot for the variable
        llvm_type = CSTAR_TYPE_MAP[node.inferred_type]
        alloca    = self.builder.alloca(llvm_type, name=node.name)
        # Compile the value expression (returns an llvmlite Value)
        val       = node.value.accept(self)
        # Store the value into the stack slot
        self.builder.store(val, alloca)
        self.env[node.name] = alloca

    def visit_BinOpNode(self, node: BinOpNode):
        left  = node.left.accept(self)
        right = node.right.accept(self)
        if node.result_type == 'int':
            if node.op == '+': return self.builder.add(left, right,  name='addtmp')
            if node.op == '-': return self.builder.sub(left, right,  name='subtmp')
            if node.op == '*': return self.builder.mul(left, right,  name='multmp')
            if node.op == '/': return self.builder.sdiv(left, right, name='divtmp')
        elif node.result_type == 'float':
            if node.op == '+': return self.builder.fadd(left, right, name='faddtmp')
            # ... float operations

    def visit_IntLiteralNode(self, node: IntLiteralNode):
        return ir.Constant(ir.IntType(32), node.value)

    def visit_IdentifierNode(self, node: IdentifierNode):
        # Load the value from the stack slot (alloca pointer)
        ptr = self.env[node.name]
        return self.builder.load(ptr, name=node.name)

    def visit_ReturnNode(self, node: ReturnNode):
        if node.value:
            val = node.value.accept(self)
            self.builder.ret(val)
        else:
            self.builder.ret_void()


def emit_object_code(module: ir.Module, output_path: str):
    """Takes our llvmlite module and uses LLVM to compile it to a native object file."""
    binding.initialize()
    binding.initialize_native_target()
    binding.initialize_native_asmprinter()

    llvm_ir     = str(module)
    llvm_mod    = binding.parse_assembly(llvm_ir)
    llvm_mod.verify()

    target      = binding.Target.from_default_triple()
    target_machine = target.create_target_machine(opt=2)  # -O2 optimization

    with open(output_path, 'wb') as f:
        f.write(target_machine.emit_object(llvm_mod))
```

After emitting the object file, we link it with the system linker (e.g., `cc output.o -o my_program`) to produce a final executable.

---

## 4. Tech Stack Deep Dive

---

### 4.1 Why Python for the Compiler?

This might seem counterintuitive at first — we're building a *fast* language, in a *slow* language? Here's why this is not just acceptable, but actually the right call:

**1. Development Speed.** We have one month and six people. Python lets us write expressive, readable code faster than any other language. A Lexer in Python is 150 lines. In C++, it might be 500. Time-to-working-compiler is our primary constraint.

**2. The Performance Is In LLVM, Not Our Compiler.** The C\* *compiler* (the tool that translates source code) only runs once when you compile your program. It can take a few hundred milliseconds — that is completely acceptable. The program it *produces* runs at C++ speed, because LLVM generates native machine code. The compiler's speed doesn't matter. The compiled program's speed does. And that is LLVM's job.

**3. Python Is Excellent at String Processing and Trees.** Parsing is fundamentally about string manipulation and tree construction. Python's dynamic typing, `dataclasses`, and duck-typing make building and traversing AST node trees feel natural and elegant.

**4. The Entire Toolchain Integrates Beautifully.** `llvmlite` is a first-class Python library. There's no FFI pain, no language boundary to cross. We write the whole pipeline — from character 1 to native binary — in pure Python.

**5. It's Industry-Validated.** PyPy (the fast Python interpreter) is written in Python. Many production compiler research tools use Python. We're in good company.

---

### 4.2 What is LLVM? (The Plain-English Explanation)

Imagine you want to build a new programming language. You design the syntax, build the frontend, and now you need to make it *fast*. That means you need to:

- Convert your code to machine instructions specific to Intel/AMD CPUs
- Do the same for ARM CPUs (iPhones, Apple Silicon Macs, Raspberry Pis)
- Apply dozens of complex mathematical optimizations (loop unrolling, common subexpression elimination, register allocation, instruction scheduling…)
- Do all of this correctly for every platform, every OS, every CPU variant

That would take a team of specialists years to build correctly. **LLVM is that work, already done and freely available.**

**LLVM (Low Level Virtual Machine)** is an open-source compiler infrastructure project. It is not a language — it is a collection of **reusable compiler components** that any language can use as a backend. At its core, it defines a universal intermediate language called **LLVM IR**, and then provides the machinery to:

1. **Optimize** LLVM IR using hundreds of battle-tested analysis and transformation passes.
2. **Compile** LLVM IR to native machine code for any supported target (x86-64, ARM64, RISC-V, WebAssembly, and more).

LLVM was created at the University of Illinois in 2003 by Chris Lattner (who later created Swift and Mojo — our direct inspiration). Today it is the backbone of:

- **Clang** (Apple/LLVM's C/C++/Objective-C compiler)
- **Swift** (Apple's programming language)
- **Rust** (uses LLVM as its backend)
- **Kotlin Native**, **Julia**, **Zig**, **Crystal**, and dozens more

The workflow that all these languages share is exactly ours:

```
Language Frontend → LLVM IR → [LLVM Optimization] → Native Machine Code
```

**We get all of LLVM's optimizations for free, just by targeting IR.** When we emit `add i32 5, 3`, LLVM's constant folding pass will replace it with the constant `8` before the code even reaches the CPU. We don't write that optimization — we inherit it.

---

### 4.3 What is llvmlite and Why Is It Our Magic Key?

LLVM is written in C++. To use it from Python, we need a bridge. That bridge is **`llvmlite`**.

`llvmlite` is a lightweight Python binding to LLVM, developed and maintained by the **Numba project** (Numba is a JIT compiler for NumPy/Python, also built on LLVM). It exposes just enough of LLVM's API to:

- **Construct LLVM IR programmatically** using Python objects (`ir.Module`, `ir.Function`, `ir.IRBuilder`, etc.)
- **Parse and verify** LLVM IR text
- **Run optimization passes** on IR
- **Compile IR to native object code** for the host machine

**Install it:** `pip install llvmlite`

**Why `llvmlite` and not alternatives?**

| Option | Problem |
|---|---|
| `llvmlite` | ✅ Lightweight, well-documented, actively maintained, designed for embedding in Python tools |
| Full LLVM Python bindings (`llvm-py`) | Abandoned, outdated |
| Writing LLVM IR as text strings | Fragile, error-prone, no validation |
| Using `ctypes` to call LLVM C API manually | Extremely complex, brittle |

`llvmlite` hits the sweet spot: it gives us a Pythonic API that maps cleanly onto LLVM concepts, with enough coverage to build a full compiler without needing to touch C++.

**Key `llvmlite` concepts we use:**

```
ir.Module       — The top-level container. One module = one compiled source file.
ir.Function     — An LLVM function. Has a type signature and a list of BasicBlocks.
ir.IRBuilder    — The "cursor" for emitting IR instructions. You call methods like
                  builder.add(), builder.store(), builder.br() to append instructions.
ir.BasicBlock   — A sequence of instructions with no branches except at the end.
                  A function's control flow is a graph of BasicBlocks.
ir.Constant     — A compile-time constant value (e.g., the integer 5).
binding         — The llvmlite submodule for compilation: parse, optimize, emit object code.
```

---

## 5. Step-by-Step Flow Example: `let x = 5`

Let's trace a single C\* statement — `let x = 5` — through every phase of our compiler from start to finish.

---

### Step 0: The Source Code

The compiler receives this Python string as input:

```
"let x = 5\n"
```

---

### Step 1: Lexer Output

The Lexer scans character by character. It sees:

- `l`, `e`, `t` → recognized as the keyword `let`
- ` ` → whitespace, skipped
- `x` → starts an identifier, continues until non-alphanumeric → `IDENTIFIER("x")`
- ` ` → skip
- `=` → single `=` (not `==`) → `ASSIGN("=")`
- ` ` → skip
- `5` → a digit, read number → `INTEGER("5")`
- `\n` → newline → `NEWLINE`

**Output — Token List:**
```python
[
    Token(type=TokenType.LET,        value='let', line=1, column=1),
    Token(type=TokenType.IDENTIFIER, value='x',   line=1, column=5),
    Token(type=TokenType.ASSIGN,     value='=',   line=1, column=7),
    Token(type=TokenType.INTEGER,    value='5',   line=1, column=9),
    Token(type=TokenType.NEWLINE,    value='\n',  line=1, column=10),
    Token(type=TokenType.EOF,        value='',    line=2, column=1),
]
```

---

### Step 2: Parser Output

The Parser calls `parse_program()`, which calls `parse_statement()`, which sees `LET` and calls `parse_let_decl()`:

1. `consume(LET)` → `let` consumed ✓
2. `consume(IDENTIFIER)` → `x` consumed, `name = "x"` ✓
3. No `COLON` seen → no type annotation
4. `consume(ASSIGN)` → `=` consumed ✓
5. `parse_expression()` → calls down the grammar chain → `parse_primary()` → sees `INTEGER("5")` → returns `IntLiteralNode(value=5)` ✓
6. Returns `LetDeclNode(name="x", value=IntLiteralNode(5), type_annotation=None)`

**Output — AST:**
```
ProgramNode
  └── LetDeclNode
        ├── name: "x"
        ├── type_annotation: None
        ├── inferred_type: None   ← not yet filled in
        └── value: IntLiteralNode(value=5)
```

---

### Step 3: AST (Data Structure)

The AST is now the live Python object tree shown above. No transformation happens in this "phase" — Phase 3 is the structure itself. The Semantic Analyzer will now *receive* this tree and walk it.

---

### Step 4: Semantic Analyzer Output

`SemanticAnalyzer.visit_ProgramNode` iterates the body and calls `visit_LetDeclNode`:

1. Calls `node.value.accept(self)` → dispatches to `visit_IntLiteralNode` → returns `'int'`
2. No type annotation to check against.
3. Sets `node.inferred_type = 'int'`
4. Calls `self.scope.define('x', 'int')` → `x` is now in the symbol table

**Output — Annotated AST (same tree, now with type info):**
```
ProgramNode
  └── LetDeclNode
        ├── name: "x"
        ├── type_annotation: None
        ├── inferred_type: "int"   ← ✅ now filled in
        └── value: IntLiteralNode(value=5)
```

**Symbol Table:**
```python
{ "x": "int" }
```

---

### Step 5: Code Generator Output

`CodeGenerator.visit_LetDeclNode` runs:

1. Looks up `node.inferred_type = 'int'` → `CSTAR_TYPE_MAP['int']` = `ir.IntType(32)`
2. Emits: `alloca i32, name="x"` → allocates a 32-bit integer slot on the stack
3. Visits the value: `visit_IntLiteralNode(5)` → returns `ir.Constant(ir.IntType(32), 5)`
4. Emits: `store i32 5, i32* %x` → stores the constant 5 into the stack slot

**Output — LLVM IR (as text):**
```llvm
; ModuleID = "cstar_module"
target triple = "x86_64-unknown-linux-gnu"

define i32 @main() {
entry:
  %x = alloca i32
  store i32 5, i32* %x
  ret i32 0
}
```

---

### Step 6: LLVM Optimization + Machine Code

`llvmlite`'s `binding` layer takes this IR and:

1. **Parses and verifies** the IR for correctness.
2. **Runs optimization passes** (with `-O2`): since `x` is never read after being stored, LLVM's dead store elimination pass may remove the `store` entirely. Constant propagation runs, etc.
3. **Selects x86-64 instructions** and emits machine code.

**Output — Native x86-64 assembly (conceptually):**
```asm
main:
  xor  eax, eax   ; return 0
  ret
```

LLVM optimized away the entire variable (since it's never used after assignment) and emitted a minimal, perfectly correct executable. **This is exactly the same optimization a production C++ compiler would make.**

The compiled program now runs as a native binary. Zero Python overhead. Zero interpreter. Pure machine code.

---

## 6. Project File Structure

We propose the following directory structure for the repository:

```
cstar/
│
├── README.md                  ← Project overview (link to this document)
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
│   ├── hello.cstar
│   ├── fibonacci.cstar
│   └── sorting.cstar
│
├── tests/                     ← Unit tests (one file per phase)
│   ├── test_lexer.py
│   ├── test_parser.py
│   ├── test_semantic.py
│   └── test_codegen.py
│
├── docs/
│   └── CSTAR_LANGUAGE_SPEC.md ← C* language reference (syntax, types, keywords)
│
└── requirements.txt           ← llvmlite (and any other deps)
```

**The `compiler.py` entry point** wires all phases together:

```python
# cstar/compiler.py

import sys
from .lexer    import Lexer
from .parser   import Parser
from .semantic import SemanticAnalyzer
from .codegen  import CodeGenerator, emit_object_code

def compile_file(source_path: str, output_path: str):
    with open(source_path, 'r') as f:
        source = f.read()

    print(f"[1/4] Lexing      {source_path}...")
    tokens = Lexer(source).tokenize()

    print(f"[2/4] Parsing     ...")
    ast = Parser(tokens).parse_program()

    print(f"[3/4] Analyzing   ...")
    SemanticAnalyzer().visit_ProgramNode(ast)

    print(f"[4/4] Generating  LLVM IR and compiling to {output_path}...")
    module = CodeGenerator().compile(ast)
    emit_object_code(module, output_path)

    print(f"✅ Done. Link with: cc {output_path} -o my_program")

if __name__ == '__main__':
    compile_file(sys.argv[1], sys.argv[2])
```

---

## 7. Team Responsibilities & Ownership

| Module | Owner(s) | Key Deliverable |
|---|---|---|
| `token.py` + `lexer.py` | Member 1 | Complete tokenizer with INDENT/DEDENT support and good error messages |
| `ast_nodes.py` | Member 2 | All node dataclasses reviewed and agreed upon by the whole team |
| `parser.py` | Members 2 & 3 | Full recursive descent parser for all C\* constructs |
| `semantic.py` | Members 4 & 5 | Type checker, scope resolution, symbol table |
| `codegen.py` | Member 6 | llvmlite IR generation + object code emission |
| `tests/` | All members | Each member writes tests for their own module |
| `compiler.py` + integration | Team Lead | Wires pipeline, handles CLI, integration tests |

**Development order:**
1. `token.py` and `ast_nodes.py` — these are dependencies of everything else. Start here. The whole team should review `ast_nodes.py` together before anyone writes a parser or code generator.
2. `lexer.py` — can be developed in parallel with the AST.
3. `parser.py` — depends on both the Lexer and the AST nodes.
4. `semantic.py` — depends on the Parser output.
5. `codegen.py` — depends on the semantic output. Can be prototyped in parallel once AST nodes are stable.

---

## 8. Glossary

| Term | Definition |
|---|---|
| **Token** | A single meaningful unit of source code (a keyword, identifier, operator, literal). The output of the Lexer. |
| **AST (Abstract Syntax Tree)** | A tree of Python objects representing the grammatical structure of a program. The central data structure of the compiler. |
| **Lexer / Tokenizer** | The compiler phase that converts raw source text into a list of tokens. |
| **Parser** | The compiler phase that converts a list of tokens into an AST. |
| **Semantic Analyzer** | The compiler phase that validates the AST for type correctness and scope validity. |
| **Code Generator** | The compiler phase that converts the AST into LLVM IR. |
| **LLVM IR** | A platform-neutral, strongly-typed intermediate language that LLVM can optimize and compile to machine code. |
| **llvmlite** | A Python library that provides bindings to LLVM, allowing us to construct and compile LLVM IR from Python. |
| **LLVM** | An open-source compiler infrastructure. It takes LLVM IR and produces optimized native machine code. |
| **Symbol Table** | A data structure used by the Semantic Analyzer to track variable names, their types, and their scope. |
| **Recursive Descent** | A top-down parsing strategy where each grammar rule maps to a function that calls other functions for sub-rules. |
| **SSA (Static Single Assignment)** | A property of LLVM IR where each variable is assigned exactly once. This simplifies optimization. |
| **Visitor Pattern** | A design pattern where an operation on a tree is defined externally in a Visitor object, rather than inside the node classes. Used by our Semantic Analyzer and Code Generator. |
| **INDENT / DEDENT** | Special tokens emitted by the Lexer when the indentation level of the source code increases or decreases. Used for Python-style block structure without braces. |
| **Constant Folding** | An LLVM optimization that evaluates constant expressions at compile time (e.g., replacing `5 + 3` with `8`). |
| **alloca** | An LLVM IR instruction that allocates space on the stack for a local variable. |

---

*Document maintained by the C\* Team Lead. Last updated: project kickoff.*
*Questions? Open an issue on GitHub or bring it to the next team meeting.*
