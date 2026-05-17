---
title: "Syntax Reference"
description: "Markdown, math, and formatting quick reference"
author: "Daftar"
date: 2025-01-01
tags:
  - reference
weight: 2
---

## 1 Text & Structure

### 1.1 Inline Formatting

| Syntax              | Output            |
| ------------------- | ----------------- |
| `**bold**`          | **bold**          |
| `*italic*`          | _italic_          |
| `~~strikethrough~~` | ~~strikethrough~~ |
| `` `inline code` `` | `inline code`     |
| `[link text](url)`  | hyperlink         |

### 1.2 Headings & Structure

Only `##` (chapter) and `###` (subsection) are used inside Daftar notes. `#` is reserved for the page title set in front matter. Using `####` and deeper is fine for sub-structure within a subsection page.

Horizontal rules `---` and explicit `<hr>` tags are stripped by the paged view and can be used freely in source without appearing in the output.

### 1.3 Blockquotes

Prefix lines with `>`:

> A good notation has a subtlety and suggestiveness which at times make it seem almost like a live teacher.
>
> — Bertrand Russell

Nested blockquotes with `>>` work too.

### 1.4 Lists

Unordered — use `-`, `*`, or `+`:

- Item one
- Item two
  - Nested item (indent with 2 spaces)
  - Another nested item

Ordered:

1. First step
2. Second step
   1. Sub-step A
   2. Sub-step B
3. Third step

Task lists (rendered as checkboxes):

- [x] Completed item
- [ ] Pending item

## 2 Math

### 2.1 Inline Math

Wrap expressions in single dollar signs: `\$...\$`

The quadratic formula is $x = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}$.

Euler's identity: $e^{i\pi} + 1 = 0$.

### 2.2 Display Math

Wrap in `\$\$...\$\$` on its own lines:

$$
\int_{-\infty}^{\infty} e^{-x^2}\, dx = \sqrt{\pi}
$$

$$
\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0\varepsilon_0 \frac{\partial \mathbf{E}}{\partial t}
$$

### 2.3 Math Environments

Multi-line aligned equations use `\\begin{aligned}...\\end{aligned}`:

$$
\begin{aligned}
  (a+b)^2 &= a^2 + 2ab + b^2 \\
  (a-b)^2 &= a^2 - 2ab + b^2 \\
  (a+b)(a-b) &= a^2 - b^2
\end{aligned}
$$

Matrices:

$$
A = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix}
$$

## 3 Code

### 3.1 Fenced Code Blocks

Open and close with triple backticks. Add a language name for semantic markup (syntax colouring is handled by the active theme):

```python
def fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)
```

Supported language tags include `python`, `js`, `ts`, `bash`, `sql`, `go`, `rust`, `c`, `cpp`, `java`, `r`, `julia`, `latex`, `yaml`, `toml`, `json`, `html`, `css`, `diff`, and many more.

### 3.2 Code Example Gallery

```python
# Python
import numpy as np

A = np.array([[1, 2], [3, 4]])
eigenvalues, eigenvectors = np.linalg.eig(A)
```

```bash
# Shell
hugo serve --buildDrafts --navigateToChanged
```

```sql
-- SQL
SELECT student_id, AVG(score) AS avg_score
FROM grades
GROUP BY student_id
HAVING AVG(score) > 80
ORDER BY avg_score DESC;
```

### 3.3 Inline Code in Math Context

You can mix prose, inline code, and math freely:

The function `softmax` maps a vector $\mathbf{z} \in \mathbb{R}^K$ to a probability distribution:

$$
\text{softmax}(\mathbf{z})_i = \frac{e^{z_i}}{\sum_{j=1}^K e^{z_j}}
$$

## 4 Tables & Callouts

### 4.1 Tables

Standard Markdown tables with optional alignment:

|  Symbol  | Name             |    Value |
| :------: | :--------------- | -------: |
|  $\pi$   | Pi               | 3.14159… |
|   $e$    | Euler's number   | 2.71828… |
|  $\phi$  | Golden ratio     | 1.61803… |
| $\gamma$ | Euler–Mascheroni | 0.57721… |

Left-align with `|:---|`, centre with `|:---:|`, right-align with `|---:|`.

### 4.2 Raw HTML Callouts

Since `unsafe = true` is set in `hugo.toml`, you can use raw HTML for callouts or custom elements:

<blockquote style="border-left: 3px solid var(--c-accent, #9a3838); padding: 0.5rem 1rem; margin: 1rem 0; background: var(--c-accent-soft, rgba(154,56,56,0.07));">
<strong>Note</strong> — Raw HTML is allowed in content files. Use CSS variables from the active theme so callouts adapt to all four themes automatically.
</blockquote>

### 4.3 Images

```markdown
![Alt text](path/to/image.png)
![Alt text](path/to/image.png "Optional title")
```

Place images in `static/` and reference them with a root-relative path:

```markdown
![Diagram](/images/circuit-diagram.png)
```
