# Building the thesis on Windows

Open this folder in VS Code and open `main.tex`. After installing tools or changing
PATH, fully close and reopen VS Code so it inherits the new PATH.

- Build: press **Ctrl+Alt+B** (LaTeX Workshop: Build LaTeX project).
- Preview: press **Ctrl+Alt+V** (LaTeX Workshop: View LaTeX PDF file).
  The PDF opens in a VS Code tab and refreshes automatically after builds.
- Saving a TeX source triggers an automatic build.
- Compiler diagnostics appear in Problems (**Ctrl+Shift+M**). Full output is
  available through the LaTeX Workshop output panel.

The configured recipe always builds `main.tex` using `latexmk -pdf`, PDFLaTeX,
SyncTeX, file/line diagnostics, and stopping on the first error. Latexmk detects
the biblatex control file and runs Biber, then repeats PDFLaTeX as needed.
MiKTeX installs missing packages into the user installation automatically.

From a new PowerShell terminal in this folder:

```powershell
latexmk -pdf -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error main.tex
```

The output is `main.pdf` in the project root. The PDF that existed before setup
and the original `main.bbl` are preserved in `pdf-backups/`. Do not run cleanup
commands if you need to retain generated auxiliary files. Git ignore rules do
not untrack the PDF or BBL already tracked by this repository.

The current thesis contains no citation commands. Consequently Biber can process
the bibliography successfully while the printed bibliography remains empty.
Add citations as part of normal thesis writing when appropriate; setup does not
insert citations or change bibliography content.
