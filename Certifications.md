# Certifications (`\cert`)

Create a certification entry with optional expiration and link.

## Keys
- `layout` — 1, 2, or 3 (default 1)
- `title` — certification name
- `organization` — issuing body
- `date` — date earned
- `expiration` — optional expiration
- `link` — optional URL

## Example

```latex
\cert[
    layout=2,
    title={Knitting Instructor},
    organization={Knitting University},
    date=Aug 2025,
    expiration=Aug 2027,
]{
}
```

```
