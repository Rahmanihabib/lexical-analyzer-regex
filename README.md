# lexical-analyzer-regex
# Regex-Based Lexical Analyzer in Python

**Course:** Compilation
**Topic:** Building a lexical analyzer with regular expressions
**Language:** Python 3 (`re` and `collections.Counter`)

---

## Table of Contents

1. Introduction
2. Goals
3. Project Structure
4. Key Concepts
5. How the Code Works
6. Input and Output
7. Example Run
8. Notes and Limitations
9. Conclusion

---

## 1. Introduction

The lexical analyzer (scanner) is the first phase of a compiler. It reads source code as plain text and cuts it into **tokens**, ignores what is not needed, and reports characters it cannot recognize.

In this project every token type is described by a **regular expression**. All the expressions are merged into one pattern, and Python's `re` module scans the text and finds the tokens automatically.

## 2. Goals

- Understand what a scanner does inside a compiler.
- Describe token rules with regular expressions.
- Combine several rules into one pattern using named groups.
- Detect invalid characters with their line and column.
- Produce statistics about the recognized tokens.

## 3. Project Structure

```text
lexical-analyzer-regex/
├── lexer_regex.py
└── README.md
```

| File | Role |
|---|---|
| `lexer_regex.py` | Token rules, scanner function, and a test program. |
| `README.md` | This documentation. |

## 4. Key Concepts

**Lexeme:** the exact text found in the source, such as `while` or `2.5`.

**Token:** the category given to a lexeme.

| Lexeme | Token |
|---|---|
| `int` | KEYWORD |
| `x` | IDENTIFIER |
| `=` | ASSIGNMENT |
| `10` | INTEGER |
| `2.5` | REAL |
| `>=` | OPERATOR |
| `;` | SEPARATOR |

**Regular expression:** a written description of the shape of a token, for example `\d+` for one or more digits.

**Named group:** a part of a pattern with a name, written `(?P<NAME>...)`. It tells us which rule matched.

**Lexical error:** a character that no rule accepts, such as `@`.

## 5. How the Code Works

### 5.1 Imports and keywords

```python
import re
from collections import Counter

KEYWORDS = {"if", "else", "while", "int", "float"}
```

`re` provides regular expressions. `Counter` counts tokens by type. Keywords look like identifiers, so the scanner first matches a word as an IDENTIFIER, then checks this set.

### 5.2 Token specification

```python
TOKEN_SPECIFICATION = [ ... ]
```

A list of pairs `(name, regex)`.

| Name | Regex | Matches |
|---|---|---|
| COMMENT | `//[^\n]*` | `//` up to the end of the line |
| NUMBER | `\d+(\.\d+)?` | `10`, `2.5` |
| IDENTIFIER | `[A-Za-z_][A-Za-z0-9_]*` | `x`, `age1`, `_tmp` |
| OPERATOR | `==\|!=\|<=\|>=\|[+\-*/<>]` | `==`, `>=`, `+` |
| ASSIGNMENT | `=` | `=` |
| SEPARATOR | `[;,(){}]` | `;`, `(` |
| WHITESPACE | `\s+` | spaces, tabs, newlines |
| INVALID | `.` | any other character |

**The order matters.** At each position the first rule that matches wins:
- COMMENT is before OPERATOR, otherwise `//` would be read as two `/` operators.
- OPERATOR is before ASSIGNMENT, so `==` is not read as two `=`.
- INVALID is last because it accepts any character.

### 5.3 Building one pattern

```python
pattern = "|".join(
    f"(?P<{name}>{regex})" for name, regex in TOKEN_SPECIFICATION
)
```

Each rule becomes a named group and the groups are joined with `|` (or).

### 5.4 Scanning

```python
for match in re.finditer(pattern, source_code):
    token_type = match.lastgroup
    lexeme = match.group()
```

`re.finditer()` walks through the text from left to right. `match.lastgroup` gives the rule name, and `match.group()` gives the matched text.

### 5.5 Classification

- COMMENT and WHITESPACE are ignored.
- INVALID creates an error message with line and column.
- An IDENTIFIER found in `KEYWORDS` becomes KEYWORD.
- A NUMBER becomes REAL if it contains `.`, otherwise INTEGER.
- Valid tokens are stored as `(type, lexeme, line)`.

### 5.6 Line and column tracking

The starting line and column are saved **before** updating the counters, so errors report where the lexeme begins. After each match:
- if the lexeme contains a newline, the line increases and the column restarts after the last newline;
- otherwise the column grows by the lexeme length.

### 5.7 Statistics

```python
statistics = Counter(token[0] for token in tokens)
```

Counts how many tokens belong to each type.

## 6. Input and Output

**Input:** a Python string in the `source` variable at the end of the file.

**Output:** three results.

```python
tokens, errors, statistics = lexical_analysis(source)
```

| Result | Content |
|---|---|
| `tokens` | Tuples `(type, lexeme, line)` |
| `errors` | Messages with line and column |
| `statistics` | A `Counter` of token types |

## 7. Example Run

```bash
python lexer_regex.py
```

Test input:

```c
int x = 10; // initialize x
float y = 2.5;
```

Expected result:

```text
TOKENS:
('KEYWORD', 'int', 1)
('IDENTIFIER', 'x', 1)
('ASSIGNMENT', '=', 1)
('INTEGER', '10', 1)
('SEPARATOR', ';', 1)
('KEYWORD', 'float', 2)
('IDENTIFIER', 'y', 2)
('ASSIGNMENT', '=', 2)
('REAL', '2.5', 2)
('SEPARATOR', ';', 2)

LEXICAL ERRORS:
No lexical errors.

TOKEN STATISTICS:
Total tokens: 10
ASSIGNMENT: 2
IDENTIFIER: 2
INTEGER: 1
KEYWORD: 2
REAL: 1
SEPARATOR: 2
```

The comment is recognized but not counted.

## 8. Notes and Limitations

- **Leading zeros:** `010` is accepted as an INTEGER.
- **Numbers followed by letters:** `1abc` gives INTEGER `1` then IDENTIFIER `abc`.
- **Incomplete reals:** `3.` gives INTEGER `3`, then an error for the lone `.`.
- **Lone `!`:** gives an error, because only `!=` is a valid operator.
- **Columns:** the column appears only in error messages, not in token tuples.

## 9. Conclusion

With regular expressions, the whole scanner is short: the rules are a list, and Python's engine does the matching. The price is that the mechanism is hidden. Writing the same scanner as an NFA shows the states and transitions explicitly.