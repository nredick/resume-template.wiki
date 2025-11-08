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

### Awards

```latex
\section{Awards}
\award[
    layout=2,
    title=Best Paper Award,
    organization=Conference on X,
    date=2023,
    amount=\$500
]{
    Short description (optional).
}
```

### Skills (lists)

```latex
\section{Skills (by line)}
\skills[
    name={Some Skills},
]{
    Juggling, Baking, Origami, Whittling, Gardening
}
```

### Skills (bars)

```latex
\section{Skills (with bars)}
\skillbar[width=5, percent=80, textcolor=white, height=0.6, rounding=7pt, layout=3]{Yodelling}
\skillbar[width=5, percent=60, textcolor=white, height=0.6, rounding=6pt, layout=3]{Juggling}
```

### Certifications

```latex
\section{Certifications}
\cert[
    layout=2,
    title={Knitting Instructor},
    organization={Knitting University},
    date=Aug 2025,
    expiration=Aug 2027,
]{
}
```

### Teaching

```latex
\section{Teaching}
\teaching[
    layout=3,
    course={ENG 100: Spelling},
    institution={Example College},
    location={Test Town, EX},
    date=\daterange{2025/04/01}{2025/06/06},
]{
    \begin{resumeitemize}
        \item Designed course materials and assessments
    \end{resumeitemize}
}
```

### Field work

```latex
\section{Field Work}
\field[
    layout=3,
    activity=Lamp Post Inspection,
    who={City of Chicago},
    location={Chicago, IL},
    date=Sept 2025,
    length={3 days},
]{
    \begin{resumeitemize}
        \item Conducted visual inspections and recorded data
    \end{resumeitemize}
}
```

### Publications / Bibliography (papers vs talks)

```latex
% Print talks only (assuming talk entries are type=misc or keyword=talk)
\printbibliography[heading=subbibliography,title={Talks},type=misc]

% Print papers (everything not marked as talk)
\printbibliography[heading=subbibliography,title={Papers},nottype=misc]
```