# Awards (`\award`)

Use `\award` to add honors, grants, or awards, etc.

## Keys
- `layout` — 1 or 2 (default 2)
- `title` — award title
- `organization` — awarding body
- `date` — year or full date
- `amount` — optional amount or note

## Examples

```latex
\award[
    layout=2,
    title=Best Paper Award,
    organization=Conference on X,
    date=2023,
    amount=\$500
]{
    Short description here (optional).
}
```
