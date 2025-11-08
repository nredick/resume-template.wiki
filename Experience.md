# Experience (`\experience`)

Creates an experience, job, or project entry. Similar API to `\edu`.

## Keys
- `layout` — 1, 2, or 3 (default 2)
- `title` — the role or title
- `company` — organization name
- `location` — location text
- `date` — date or `\daterange{start}{end}`
- `link` — optional URL to the company or project

## Examples

Two-line default:

```latex
\experience[
    layout=2,
    title=Job Title,
    company=Company Name,
    location={City, ST},
    date=\daterange{2022/06/01}{2022/08/01},
    link=https://example.com
]{
    \begin{resumeitemize}
        \item Bullet 1
    \end{resumeitemize}
}
```

Three-column (date on left):

```latex
\experience[layout=3,title=Dev,company=Org,date=2024]{
    Description or bullets here
}
```

Notes:
- When `link` is provided the company name is wrapped in an href (or printed as a link depending on layout).

```
