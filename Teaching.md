# Teaching (`\teaching`)

Teaching entries are like experience entries but for courses taught.

## Keys
- `layout` — 1, 2, or 3
- `course` — course title
- `institution` — institution name
- `location` — optional location
- `date` — date or `\daterange{start}{end}`
- `link` — optional URL

## Example

```latex
\teaching[
    layout=3,
    course={ENG 100: Spelling},
    institution={Example College},
    location={Test Town, EX},
    date=\daterange{2025/04/01}{2025/06/06},
]{
    \begin{resumeitemize}
        \item Description of responsibilities
    \end{resumeitemize}
}
```

<!-- Notes:
- Behaves like `\experience` with different key names; `layout` controls presentation. -->
