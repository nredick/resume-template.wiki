# Education (`\edu`)

The `\edu` command creates an education entry. It accepts key/value options and an optional description argument.

## Keys
- `layout` — 1, 2, or 3 (default 2)
- `name` — Institution name
- `date` — date or `\daterange{start}{end}`
- `location` — optional
- `gpa` — optional GPA
- `degree` — optional degree text

## Examples

```latex
\edu[
    layout=2,
    name=University of Example,
    location={Example City, EX},
    date={May 2024},
    gpa=3.83/4.00,
    degree=BSc
]{
    \begin{resumeitemize}
        \item Thesis: "Example Thesis Title"
    \end{resumeitemize}
}

Notes:
- Omit `gpa` if you don't want to show it.
- The description argument is optional and can contain `resumeitemize` lists.
