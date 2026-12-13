# Лабораторна робота № 3

Навчальний проєкт `lab-markdown` показує, як оформити в Markdown таблицю, математичні формули й текстову діаграму та зібрати звіт у двох форматах.

- [Вихідний звіт Markdown](docs/report.md)
- [Версія HTML](dist/report.html)
- [Версія PDF](dist/report.pdf)

## Збирання звіту

Для збирання потрібен Pandoc. Для PDF також потрібен Tectonic із пакунком шрифтів CM Unicode. Команди запускають із папки, у якій міститься цей README.

```powershell
New-Item -ItemType Directory -Force dist | Out-Null
pandoc docs/report.md --from=gfm+tex_math_dollars --standalone --mathml --metadata=lang:uk-UA --metadata="pagetitle:Лабораторна робота № 3" --output=dist/report.html
pandoc docs/report.md --from=gfm+tex_math_dollars --pdf-engine=tectonic --pdf-engine-opt=--bundle=https://data1b.fullyjustified.net/tlextras-2022.0r0.tar --metadata=lang:uk-UA --variable=papersize:a4 --variable=geometry:vmargin=15mm,hmargin=19mm --variable=fontsize:10pt --variable=mainfont:cmunrm.otf --variable=mainfontoptions:BoldFont=cmunbx.otf --variable=mainfontoptions:ItalicFont=cmunti.otf --variable=mainfontoptions:BoldItalicFont=cmunbi.otf --variable=monofont:cmuntt.otf --output=dist/report.pdf
```

За потреби файл Word можна зібрати такою командою.

```powershell
pandoc docs/report.md --from=gfm+tex_math_dollars --metadata=lang:uk-UA --output=dist/report.docx
```
