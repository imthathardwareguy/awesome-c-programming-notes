\# Selection Statements in C



Besides expressions, C has other types of statements. They mainly fall into three categories:



1\. \*\*Selection Statements:\*\* Conditional statements such as `if`, `else if`, `else`, and `switch`.

2\. \*\*Iteration Statements:\*\* Loop statements such as `while`, `for`, and `do-while`.

3\. \*\*Jump Statements:\*\* Statements such as `break`, `continue`, `goto`, and `return`.



C also provides compound statements, expression statements, labeled statements, and the null statement.



\---



\## Logical Expressions



Logical expressions are used to evaluate conditions as either \*\*true\*\* or \*\*false\*\*.



In C, relational, equality, and logical operators are commonly used to create logical expressions.



C treats:



\- `0` as false.

\- Any non-zero value as true.



Comparison and logical operators produce `1` (true) or `0` (false).



\---



\## Relational Operators in C



Relational operators are used to compare values or expressions.



They can compare integer and floating-point values, including mixed numeric types.



Relational operators are left-associative and produce either `1` (true) or `0` (false).



| Symbol | Meaning |

| :--- | :--- |

| `<` | Less than |

| `>` | Greater than |

| `<=` | Less than or equal to |

| `>=` | Greater than or equal to |



\---



\## Equality Operators



Equality operators are used to check whether two values are equal or different.



Like relational operators, they are left-associative and produce either `1` (true) or `0` (false).



However, equality operators have lower precedence than relational operators.



| Symbol | Meaning |

| :--- | :--- |

| `==` | Equal to |

| `!=` | Not equal to |



\---



\## Logical Operators



C provides three logical operators: \*\*AND\*\*, \*\*OR\*\*, and \*\*NOT\*\*.



These operators are used to combine or reverse conditions and create more complex logical expressions.



Logical operators treat:



\- Any non-zero operand as true.

\- A zero operand as false.



They always produce either `1` (true) or `0` (false).



| Symbol | Meaning |

| :--- | :--- |

| `!` | Logical NOT (Negation) |

| `\&\&` | Logical AND |

| `\\|\\|` | Logical OR |



The logical NOT (`!`) operator is unary, while logical AND (`\&\&`) and logical OR (`||`) are binary operators.



\### How Logical Operators Work



1\. \*\*`!expr`:\*\* Produces `1` if `expr` is `0`; otherwise, it produces `0`.

2\. \*\*`expr1 \&\& expr2`:\*\* Produces `1` if both expressions are non-zero; otherwise, it produces `0`.

3\. \*\*`expr1 || expr2`:\*\* Produces `1` if at least one expression is non-zero; otherwise, it produces `0`.



\---



\### Short-Circuit Evaluation



Both logical AND (`\&\&`) and logical OR (`||`) use \*\*short-circuit evaluation\*\*.



This means the left operand is evaluated first, and the right operand is evaluated only if necessary.



\- \*\*Logical AND (`\&\&`):\*\* If the left operand is false, the right operand is not evaluated.

\- \*\*Logical OR (`||`):\*\* If the left operand is true, the right operand is not evaluated.



\### Example



```c

(i != 0) \&\& (j / i > 0)

```



Normally, the logical AND operator evaluates the left operand (`i != 0`) first.



If `i` is non-zero, the right operand (`j / i > 0`) is also evaluated.



However, if `i` is `0`, the left operand becomes false.



Since logical AND requires both conditions to be true, the entire expression is false.



Therefore, C skips evaluating the right operand.



\*\*Key Point:\*\* Short-circuit evaluation prevents division by zero in this example because `j / i` is evaluated only when `i` is non-zero.

