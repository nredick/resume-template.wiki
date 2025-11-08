<!-- # Header / Links -->

This page documents `\resumeheader`, `\resumeheaderlink`, and `\inlinelocation`.

## \resumeheader

Usage:

```latex
\resumeheader[alignment=c,firstname=Jane,lastname=Doe,subtitle={Job Title},location={City, ST}]{
    <link group here>
}
```

Keys:
- alignment: `c`, `l`, or `r` (center/left/right)
- firstname, lastname: displayed large at top
- subtitle: optional smaller subtitle under the name
- location: optional location printed under the name when using header-level location

Second argument: the link group. Use `\resumeheaderlink` and `\inlinelocation` inside.

## \resumeheaderlink

Usage:

```latex
\resumeheaderlink{mailto:you@example.com}{you@example.com}[\faEnvelope]
```

Arguments:
- 1: URL/href
- 2: printable text
- 3 (optional): icon or text to show before the link

If the third argument is omitted, the link text is shown without an icon.

## \inlinelocation

Usage:

```latex
\inlinelocation{New York, NY}[\faIcon{map-marker-alt}]
```

This prints an icon (optional) and the supplied location in-line with other header links.

## Using the separator

Add a separator character between different header links by inserting the `\separator` command between `\resumeheaderlink` / `\inlinelocation` items. The class defines a default separator character and spacing; you can override both.

Examples:

```latex
% use the default separator (defined in resume.cls)
\inlinelocation{New York, NY}\separator
\resumeheaderlink{mailto:email@domain.com}{email@domain.com}[\faEnvelope]\separator
\resumeheaderlink{https://github.com/username}{username}[\faGithub]
```

<!-- The separator implementation (in `resume.cls`) is:

```tex
% default separator character
\newcommand{\defaultseparator}{|}
% horizontal spacing environment
\newcommand{\defaulthspacing}{2pt}
% separator command with optional override
\NewDocumentCommand{\separator}{O{\defaultseparator}}{%
    \hspace{\defaulthspacing}#1\hspace{\defaulthspacing}
}
```

So you can override the character inline:

```latex
\separator[/]\separator
```

Or change the global default in your preamble before `\begin{document}`:

```latex
\renewcommand{\defaultseparator}{$|$}
\renewcommand{\defaulthspacing}{3pt}
``` -->

## Link icons and customization

By default, link icons are provided via `fontawesome5` and the class defines a `\defaultlinkicon` (a link glyph). Use the optional third argument to `\resumeheaderlink` to supply an icon, e.g. `[...]` with `\faEnvelope` or `\faGithub`.

If icons fail to render (missing package), remove the optional icon argument or replace it with text. To change the default link icon globally, edit `\newcommand{\defaultlinkicon}{\faLink}` in `resume.cls` or redefine `\linkicon` in your preamble.

## Full header example

```latex
\resumeheader[
        alignment=c,
        firstname=Jane,
        lastname=Doe,
        subtitle={Curriculum Vitae},
]{
        \inlinelocation{New York, NY}\separator
        \resumeheaderlink{tel:+01234567890}{+0 (123) 456-7890}[\faPhone]\separator
        \resumeheaderlink{mailto:email@domain.com}{email@domain.com}[\faEnvelope]\separator
        \resumeheaderlink{https://linkedin.com/in/username}{username}[\faLinkedin]\separator
        \resumeheaderlink{https://github.com/username}{username}[\faGithub]
}
```