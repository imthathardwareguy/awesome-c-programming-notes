# Expressions in C Programming

Expressions are combinations of values, variables, and operators that produce a result.

C makes extensive use of expressions to perform calculations, compare values, and assign results to variables.

Operators are the basic building blocks of expressions.

### Common Operators Used in Expressions

- **Arithmetic Operators:** Perform calculations such as addition, subtraction, multiplication, and division.
- **Relational Operators:** Compare two values or expressions.
- **Logical Operators:** Combine or reverse conditions.

C also provides many other operators for different purposes.

---

## 1. Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations.

They can be classified into two categories:

1. **Unary Operators:** Work on one operand.
2. **Binary Operators:** Work on two operands.

### Arithmetic Operators Table

| Unary | Binary (Additive) | Binary (Multiplicative) |
| :--- | :--- | :--- |
| `+` Unary Plus | `+` Addition | `*` Multiplication |
| `-` Unary Minus | `-` Subtraction | `/` Division |
| | | `%` Remainder (Modulus) |

### Unary Operators

Unary operators work on a single operand.

Example:

```c
int i = +1;
```

Here, the unary plus (`+`) leaves the value unchanged.

Similarly:

```c
int i = -5;
```

The unary minus (`-`) changes the sign of the value.

### Binary Operators

Binary operators work on two operands.

Example:

```c
int result = 10 + 5;
```

Here:

- `10` and `5` are operands.
- `+` is the binary addition operator.
- The expression produces the value `15`.

**Note:** The remainder operator (`%`) works only with integer types.

---

## 2. Operator Precedence and Associativity

When an expression contains multiple operators, C follows certain rules to determine how the expression is grouped.

These rules are called **operator precedence** and **associativity**.

### Operator Precedence

Operator precedence determines which operators have higher priority when grouping an expression.

Consider:

```c
i + j * k
```

This expression could be interpreted as:

```c
(i + j) * k
```

or:

```c
i + (j * k)
```

However, multiplication (`*`) has higher precedence than addition (`+`).

Therefore, C interprets the expression as:

```c
i + (j * k)
```

### Using Parentheses

Parentheses can be used to control how expressions are grouped.

Example:

```c
(i + j) * k
```

Here, addition is performed before multiplication because of the parentheses.

**Key Point:** Parentheses have priority when grouping arithmetic expressions.

---

### Arithmetic Operator Precedence

The following table shows the relative precedence of common arithmetic operators.

| Precedence (High to Low) | Operators | Type | Associativity |
| :--- | :--- | :--- | :--- |
| 1 | `++`, `--` | Postfix Increment/Decrement | Left-to-right |
| 2 | `++`, `--`, `+`, `-` | Prefix Increment/Decrement, Unary Plus/Minus | Right-to-left |
| 3 | `*`, `/`, `%` | Multiplication, Division, Remainder | Left-to-right |
| 4 | `+`, `-` | Addition, Subtraction | Left-to-right |

**Note:** This table covers common arithmetic operators, not the complete C operator precedence table.

---

### Operator Associativity

Associativity determines how operators of the same precedence are grouped.

For example:

```c
10 - 5 - 2
```

Subtraction is left-associative.

Therefore, the expression is grouped as:

```c
(10 - 5) - 2
```

Result:

```text
3
```

### Important Points

1. Precedence determines how operators of different priority are grouped.
2. Associativity determines how operators of the same precedence are grouped.
3. Parentheses can be used to make expressions clearer.
4. Precedence and associativity do not necessarily determine the order in which operands are evaluated.

**Note:** Refer to the *Operators in C* notes for more details.

---

## 3. Assignment Operators

Assignment operators are used to store values in variables.

The basic assignment operator in C is `=`.

### Simple Assignment

The assignment operator evaluates the expression on the right and stores the resulting value in the variable on the left.

### Syntax

```c
variable = expression;
```

Here:

- `variable` is the destination where the value will be stored.
- `expression` produces the value to be assigned.

### Example

```c
int i, j, k;

i = 5;              // i is now 5
j = i;              // j is now 5
k = 10 * i + j;     // k is now 55
```

### Explanation

1. `i = 5` assigns the value `5` to `i`.
2. `j = i` copies the value of `i` into `j`.
3. `k = 10 * i + j` evaluates the expression and stores the result in `k`.

Calculation:

```text
k = 10 * 5 + 5
k = 50 + 5
k = 55
```

---

### Type Conversion During Assignment

If the variable and the assigned expression have different compatible data types, C may automatically convert the value to the variable's type.

### Example

```c
int i;
float f;

i = 72.99f;  // i becomes 72
f = 136;     // f becomes 136.0
```

### Explanation

- When `72.99f` is assigned to `int i`, the fractional part is discarded.
- When `136` is assigned to `float f`, the integer is converted to a floating-point value.

### Key Points

1. C supports automatic type conversion during assignment.
2. Converting a floating-point value to an integer discards its fractional part.
3. Converting between data types may cause a loss of information.
4. Not every type conversion is valid or safe.

---

### Assignment as an Expression

Unlike some programming languages, assignment in C is an operator, not just a statement.

This means an assignment itself produces a value.

For example:

```c
int a, b;

a = (b = 10);
```

Here:

1. `10` is assigned to `b`.
2. The assignment expression `b = 10` produces the value `10`.
3. That value is assigned to `a`.

Result:

```text
a = 10
b = 10
```

---

### Chained Assignment

C allows multiple assignments to be written in a single expression.

### Example

```c
int i, j, k;

i = j = k = 0;
```

All three variables receive the value `0`.

### Explanation

The assignment operator (`=`) is **right-associative**.

Therefore, C groups the expression as:

```c
i = (j = (k = 0));
```

Step by step:

1. `0` is assigned to `k`.
2. The resulting value `0` is assigned to `j`.
3. The resulting value `0` is assigned to `i`.

Final values:

```text
i = 0
j = 0
k = 0
```

**Key Point:** Assignment operators group from right to left.

---

## 4. Lvalues in C

An **lvalue** is an expression that identifies an object in memory.

In simple terms, an lvalue refers to an object that can have a value stored in it.

Variables are common examples of lvalues.

### Example

```c
int a = 10;

a = 20;
```

Here, `a` is an lvalue because it identifies a variable where a value can be stored.

---

### Rules for Lvalues

1. The left side of a simple assignment must be a **modifiable lvalue**.
2. Ordinary variables are usually modifiable lvalues.
3. Constants and arithmetic results cannot be used as assignment destinations.
4. Some lvalues are not modifiable, such as variables declared with `const`.

### Valid Example

```c
int a;

a = 10;
```

Here, `a` is a modifiable lvalue.

### Invalid Example

```c
10 = a;
```

This is invalid because a constant cannot be assigned a new value.

### Another Invalid Example

```c
int a = 5, b = 10;

a + b = 20;
```

This is invalid because `a + b` produces a value but does not identify a modifiable object.

---

### Modifiable vs Non-Modifiable Lvalues

Not every lvalue can be modified.

### Example

```c
const int x = 10;
```

Here, `x` is an lvalue because it identifies an object.

However, it cannot be modified through `x` because it is declared with `const`.

Therefore:

```c
x = 20;  // Invalid
```

**Key Point:** Every assignment destination must be a modifiable lvalue, but not every lvalue is modifiable.

---

## Quick Summary

| Concept | Meaning |
| :--- | :--- |
| Expression | A combination of values, variables, and operators that produces a result. |
| Unary Operator | Works on one operand. |
| Binary Operator | Works on two operands. |
| Operator Precedence | Determines how operators are grouped based on priority. |
| Associativity | Determines how operators of the same precedence are grouped. |
| Assignment Operator (`=`) | Stores a value in a variable. |
| Type Conversion | Converts a value from one compatible data type to another. |
| Chained Assignment | Assigns values to multiple variables in one expression. |
| Lvalue | An expression that identifies an object. |
| Modifiable Lvalue | An lvalue that can be used as an assignment destination. |

---

## Key Takeaways

1. Expressions are used to calculate values in C.
2. Arithmetic operators can be unary or binary.
3. Operator precedence and associativity determine how expressions are grouped.
4. Parentheses help make expressions clearer.
5. Assignment is an operator that also produces a value.
6. C supports automatic conversions between compatible data types.
7. Assignment operators are right-associative.
8. The left operand of an assignment must be a modifiable lvalue.