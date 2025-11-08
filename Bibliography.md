<!-- # Bibliography & Publications -->

This template uses `biblatex` (backend `biber`) and `resume.bib` as the default bibliography file.

## How it works

- `resume.cls` loads `biblatex` with `backend=biber` and style `apa` by default. It calls `\addbibresource{resume.bib}`.
- Use `\nocite{*}` if you want to print all entries in `resume.bib`.
- At the end of the document `\printbibliography[heading=none]` prints the list.

## Troubleshooting

If you're having issues with the bibliography not appearing or build errors related to `biber`, make sure that you have named the file correctly (`resume.bib`). Then, delete all auxiliary files (`.aux`, `.bbl`, `.bcf`, `.blg`, etc.) and re-run the build process.
