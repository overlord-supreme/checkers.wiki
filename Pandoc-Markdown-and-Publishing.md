
### [Converting multiple Markdown files with links to PDF](https://stackoverflow.com/questions/14899283/converting-multiple-markdown-files-with-links-to-pdf)
```bash
pandoc *.md -o result.pdf
```

### [Converting Markdown to PDF or DOCX with Pandoc](https://www.mscharhag.com/software-development/pandoc-markdown-to-pdf)
```bash
pandoc -s -o doc.html part01.md part02.md
```

### [Pandoc Homepage](https://pandoc.org/)

### [Using Pandoc](https://www.youtube.com/watch?v=N31E_NZYQQY)
- download pandoc
- write up files in markdown
- convert to `rtf` (rich text format)
- export to `pdf` (portable document format)
```
pandoc test.md --bibliography testlibrary.bib --smart --normalize -s -o success.rtf
```

### [Academic Writing in Markdown](https://www.youtube.com/watch?v=hpAJMSS8pvs)
- note, this is *not* *Github-flavored* Markdown, which you may be more familiar with

### [Madoko: a scholarly markdown](https://www.youtube.com/watch?v=Aa-ustkfU4Y)
- might be interesting to mess with
- adds a bunch of features, styles nicely

### [MkDocs: Homepage](https://www.mkdocs.org/)
- many FOSS projects use this
```bash
pip install mkdocs # installs mkdocs
mkdocs new docs # creates new project
# `$pwd = docs`
py -m mkdocs build --clean # builds the documentation (`md` -> `html`)
py -m mkdocs serve # serves it on port `8080`
```

### [MkDocs PDF Export Plugin](https://github.com/zhaoterryy/mkdocs-pdf-export-plugin)
- way of styling and exporting the above

### [Markdown and including multiple files](https://stackoverflow.com/questions/4779582/markdown-and-including-multiple-files)
```
pandoc *.md > book.html
```

### [Building Docs Like Code: Continuous Integration for Documentation](https://www.youtube.com/watch?v=wEt_8twQctQ)
- `PR` -> `Unit Test` -> `Docs Update`
- treat doc-bugs like code-bugs
- include docs in code-review
- make part of ci/cd
- tie versioning to git
- mkdocs
  - yaml config
  - markdown text
  - themes
  - python, jinja2
  - extensions
- current setup (2019)
  - [cookiecutter (md docs)](https://github.com/cookiecutter/cookiecutter)
  - [github pages](https://pages.github.com/)
  - [Documentation Pipeline for Publishing to Github Pages.](https://github.com/UnlockedEdu/documentation-pipeline-generator)


### [Markdown CSS](https://markdowncss.github.io/)

### [MarkedStyle](https://markedstyle.com/)

### [Markdown CSS](https://github.com/kottkrig/Markdown-CSS)

