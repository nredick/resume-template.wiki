## Examples and copy-paste snippets

This page collects complete, ready-to-paste sections.

### Full header example

```latex
\resumeheader[
    alignment=c,
    firstname=Jane,
    lastname=Doe,
    subtitle={Current Job Title},
]{
    \inlinelocation{New York, NY}\separator
    \resumeheaderlink{tel:+01234567890}{+0 (123) 456-7890}[\faPhone]\separator
    \resumeheaderlink{mailto:email@domain.com}{email@domain.com}[\faEnvelope]\separator
    \resumeheaderlink{https://linkedin.com/in/username}{username}[\faLinkedin]\separator
    \resumeheaderlink{https://github.com/username}{username}[\faGithub]
}
```

### Education

```latex
\section{Education}
\edu[
    layout=3,
    name=University of Example,
    location={Example City, EX},
    date=\daterange{2022/06/01}{2022/08/01},
    gpa=3.21/4.00,
    degree=MSc
]{
    \begin{resumeitemize}
        \item Thesis: Example
    \end{resumeitemize}
}
```

### Experience

```latex

\section{Experience}
\experience[
    layout=3,
    title=Job Title,
    company=Company,
    location={Example City, EX},
    date=\daterange{2022/06/01}{2022/08/01},
    link=https://google.com
]{
    \begin{resumeitemize}
        \item Example bullet
    \end{resumeitemize}
}
```