<!-- # Global settings and customization -->

## Setting default values

Existing defaults (defined in `resume.cls`):

1. `defaultvspacing` (default=3pt)
2. `defaultseparator` (default=`|`)
   - You may set this to any character or symbol you like, perhaps try a hyphen (-) or a bullet (•)
3. `defaulthspacing` (default=pt)
   - Defines the horizontal spacing used around separators in the header link group
4. `defaultvspacing` (default=3pt)
   - Defines the vertical spacing between entries (e.g., between different `\edu` or `\experience` items)
5. `ftsize` (default=12pt)
   - Base font size used when loading the class
6. `defaultlinkicon` (default=`\faLink`)
   - Default icon used for links
7. `defaultbullet` (default=`--`)
   - Default bullet character used in `resumeitemize` lists

If you are short on space (or want to fill out the page more), try modifying `defaultvspacing` and `defaulthspacing`. `defaultvspacing` usuallly has a bigger impact on the overall spacing.

In the preamble of the `tex` document (before \begin{document}), add:

```latex
\renewcommand{<command name>}{<desired value>}
```

Example:
```latex
\renewcommand{\defaultseparator}{$\bullet$}
\renewcommand{\defaultvspacing}{2pt}
\renewcommand{\defaulthspacing}{1pt}
```

## Layout options

There are three layout styles available for most entry types (e.g., Education, Experience, Awards, Certifications, Teaching, Field):
1. Single-line layout (layout=1)
2. Two-line layout (layout=2) — default
3. Three-column layout (layout=3) — date on left

You can set the layout by passing the `layout` key to the relevant command, e.g.:

```latex
\experience[
    layout=3,
    title=Research Assistant/Project Name,
    company=University Name,
    location={Example City, EX},
    date=\daterange{2020/06/01}{2020/08/01},
    link=https://www.example.com
]{ ... }
```

You can omit the `layout` key to use the default (usually layout=2). Find more details on each command's page.

## Commands

The main commands provided by the template are:
- `\resumeheader` — main header with name, subtitle, location, and links
- `\edu` — education entry
- `\experience` — experience, job, or project entry
- `\award` — awards and honors entry
- `\skills` — skills list entry
- `\skillbar` — skill bar entry
- `\cert` — certifications entry
- `\teaching` — teaching experience entry
- `\field` — field experience entry

Each of these commands was designed to be flexible and customizable via key/value options. The command *name* doesn't actually mean you have to use it for that specific purpose; for example, you can use `\experience` command for any kind of listing that fits its key/value structure.

Each command defines a single entry. You can create multiple entries by calling the command multiple times. For example, for several education entries, call `\edu` once per institution attended.

### Item text

Each entry command accepts an optional description argument (in curly braces `{...}`) that can contain formatted text or a `resumeitemize` list. This is useful for adding details like thesis titles, bullet points, or project descriptions.

### Formatting

All formatting, in particular, consistent spacing---is handled by the command definitions in `resume.cls`. You will not need to add any vertical spacing commands (e.g., `\vspace{...}`) between entries. It is designed to look good and *consistent* out of the box.

## What it looks like

Check out the `resume-template/samples` folder for example resumes built with this template.

There are three files, each showing a different layout style:
- `resume1.tex` — single-line layout
- `resume2.tex` — two-line layout
- `resume3.tex` — two-column layout, dates on the left

These files show the layout design for each command type.

# Advanced usage

You can further customise the template by diving into the commands defined in `resume.cls` or the style document `resume.sty`.

## Margins

It can be helpful to adjust the page margins to fit more content. You can do this by modifying the `geometry` package options in `resume.cls`:

```latex
\RequirePackage[
    a4paper,
    left=0.5in,
    right=0.5in,
    top=0.5in,
    bottom=0.5in,
    footskip=18pt, % recommended not to touch this, will move the "Last updated" footer around
]{geometry}
```

## Turn off the "Last updated" footer

To disable the "Last updated" footer at the bottom of the page, comment out or remove the following line in `resume.cls`:

```latex
\AtBeginDocument{%
  \pagestyle{fancy}
  \fancyhf{}                       % clear header/footer
  \fancyfoot[C]{\footnotesize{\color{halfblack}{Last updated: \printdayon\today}}}      % center footer
%   \quad (Page \thepage/\pageref{LastPage})
  \renewcommand{\headrulewidth}{0pt}
  \renewcommand{\footrulewidth}{0pt}
}
```

## Modifying the font

The template uses the Source Sans Pro font by default. To change the font, modify the relevant lines in `resume.cls`:

```latex
\RequirePackage[default]{sourcesanspro} % sans serif
% \RequirePackage{charter} % serif
```

I have included both sans-serif (Source Sans Pro) and serif (Charter) options; uncomment the one you want to use and comment out the other. You can also replace these with any other font package you like, but these two work very well for resumes/this template.

## Changing the accent color

To change the accent color used in section headings and skill bars, modify the `\definecolor{accentcolor}{HTML}{245998}` line in `resume.sty`. For example, to use a green accent color:

```latex
\definecolor{accentcolor}{HTML}{249981} % green accent
```

<!--
## Location formatting options

1. Location on its own line, between name and links (header block)

    - With icon: `\resumeheadercontent{firstname}{lastname}[location][\faIcon{map-marker-alt}]`
    - Without icon: `\resumeheadercontent{firstname}{lastname}[location]`

2. In-line location definition, alongside the profile links: `\inlinelocation{location}[\faIcon{map-marker-alt}]`

## Template options reference

Below are the most-used commands and the options you can pass to them. These are implemented in `resume.cls` and shown with example usage in `resume.tex`.

- Global/customisation (preamble):
  - `\renewcommand{\ftsize}{12pt}` — change the base font size used when loading the class (default 12pt)
  - `\renewcommand{\defaultseparator}{<char>}` — change the separator text shown between links (default `|`)
  - `\renewcommand{\defaultvspacing}{<length>}` — change vertical spacing between entries (default `3pt`)
  - `\renewcommand{\defaulthspacing}{<length>}` — horizontal spacing used around separators (default `2pt`)

- Header and links:
  - `\resumeheader[alignment=c,firstname=...,lastname=...,subtitle=...,location=...]{...}` — main header; second argument contains formatted links (see `resume.tex`)
  - `\inlinelocation{<text>}[\faIcon{map-marker-alt}]` — inline location used inside the link group
  - `\resumeheaderlink{<href>}{<text>}[<icon>]` — creates a hyperlink with an optional icon

- Education (`\edu`):
  - Keys: `layout` (1,2,3), `name`, `date`, `location` (optional), `gpa` (optional), `degree` (optional)
  - Example (from `resume.tex`):

    ```latex
    \edu[
        layout=3,
        name=University of Example,
        location={Example City, EX},
        date=\daterange{2022/06/01}{2022/08/01},
        gpa=3.21/4.00,
        degree=MSc
    ]{ ... }
    ```

- Experience / Research / Projects (`\experience`):
  - Keys: `layout` (1,2,3), `title`, `company`, `location`, `date`, `link` (optional)
  - Example:

    ```latex
    \experience[
        layout=3,
        title=Research Assistant/Project Name,
        company=University Name,
        location={Example City, EX},
        date=\daterange{2020/06/01}{2020/08/01},
        link=https://www.example.com
    ]{ ... }
    ```

- Awards (`\award`):
  - Keys: `layout`, `title`, `organization`, `date`, `amount` (optional)

- Skill bars (`\skillbar`) and skills list (`\skills`):
  - `\skillbar[width=5,height=0.45,rounding=6.5pt,percent=50,layout=1,textcolor=black]{Label}` — draw a skill bar; `percent` controls fill
  - `\skills[name={Some Skills},layout=2]{Comma separated list or formatted items}` — layout controls left label and content area

- Certifications (`\cert`), Teaching (`\teaching`), Field (`\field`) — follow the same key/value style: `layout`, title-like field, date, location/organization, and optional `link`.

## Tips and examples

- To change the visual separator shown in the header links, set `\renewcommand{\defaultseparator}{$|$}` in the preamble.
- To use a sans-serif font (recommended), uncomment the line in `resume.tex`:

  ```latex
  \usepackage[default]{sourcesanspro}
  ```

- Bibliography: the class uses `biblatex` with `biber` as the backend. Add publications to `resume.bib` and `\printbibliography[heading=none]` will include them. Make sure you run `biber`/`latexmk` appropriately.

- Examples: see `resume.tex` for copy-paste-ready blocks for Education, Experience, Awards, Skills, and more.

If you want me to add more examples (e.g., copy-paste-ready snippets for each section), tell me which sections you want prioritized.

```

## Pages

See the detailed pages for each command/type:

- [Header](/resume-template.wiki/Header.md)
- [Education](/resume-template.wiki/Education.md)
- [Experience](/resume-template.wiki/Experience.md)
- [Awards](/resume-template.wiki/Awards.md)
- [Skills](/resume-template.wiki/Skills.md)
- [Skillbar](/resume-template.wiki/Skillbar.md)
- [Certifications](/resume-template.wiki/Certifications.md)
- [Teaching](/resume-template.wiki/Teaching.md)
- [Field](/resume-template.wiki/Field.md)
- [Bibliography](/resume-template.wiki/Bibliography.md)
- [Globals](/resume-template.wiki/Globals.md)
- [Examples](/resume-template.wiki/Examples.md)
## Repository set up

1. use template
2. default branch = main

> Note that all command options inside `[]` are _optional_ and the brackets and their contents can be removed

## Setting default values

Existing defaults:

1. `defaultvspacing` (default=0.5ex)
2. `defaultseparator` (default=|)
3.

In the preamble of the `tex` document (before \begin{document}), add:

```latex
\renewcommand{<command name>}{<desired value>}
```

## Location formatting options

1. Location on its own line, between name and links (`\resumeheadercontent` options)

    - With icon: `\resumeheadercontent{firstname}{lastname}[location][\faIcon{map-marker-alt}]`
    - Without icon: `\resumeheadercontent{firstname}{lastname}[location]`

2. In-line location definition, alongside the profile links: `\inlinelocation{location}[\faIcon{map-marker-alt}]`

<!-- ## Education section options

1. Single-line educational details

    ```latex
    \school[1]{University of Example}{Example City, EX}{May 2024}{3.83/4.00}[
        \begin{resumeitemize}
            \item Example description
        \end{resumeitemize}
    ]
    ```

2. Two-line education details (default)

    ```latex
    \school{University of Example}{Example City, EX}{May 2024}{3.83/4.00}[
        \begin{resumeitemize}
            \item Example description
        \end{resumeitemize}
    ]
    ```

    Alternatively, add the [2] parameter.

3. Without GPA: replace `school` with `schoolwithoutgpa` and delete the brackets and value for GPA

> Note that the description is optional and can be removed. --> -->
