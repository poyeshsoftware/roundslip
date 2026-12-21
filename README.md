# Roundslip

Printable two-player match records for LaTeX. Label three columns, mix played
results with empty rows, and keep row numbering and headers across page breaks.
Version 0.1.0, MIT license, copyright 2026 Poyesh Software.

## Try it

Place roundslip.sty next to a single-column document.

~~~tex
\documentclass{article}
\usepackage{roundslip}
\begin{document}
\RoundSlipHeading{Club finals}{1}{4}
\RoundSlipPlayers{Nora}{Robin}
\begin{roundslip}{A}{B}{Reason}
  \RoundSlipRow{1}{0}{Single}
  \RoundSlipBlanks{5}
\end{roundslip}
\RoundSlipSignatures
\end{document}
~~~

Compile twice with pdfLaTeX. The package uses array and longtable.
To reproduce the manual, run pdflatex roundslip.tex twice with geometry
and hyperref installed. Check the first row starts at one in each example
and that the final table continues across the page break through row 36.

## Pick a scoring convention

- For [backgammon](https://boardgammon.com/) record cumulative totals
  and the cube value in the notes. A jump from zero to four can mean a
  gammon at two. Do not sum cumulative rows.
- For [chess](https://boardgammon.com/chess/) keep players fixed even
  when colors change. Use half points on a draw and mark unplayed byes.
- For practice drills, use the third column for a correction or time
  instead. Adjust RoundSlipHeight locally for handwriting space.

These examples use fictional data. The authors maintain the linked sites.
The PDF contains the full command reference and a printable sheet.
No network connection is required. There is no automatic scoring.
