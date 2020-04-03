## Bookdown

Tech doc is constructed using [bookdown](https://bookdown.org/). Bookdown is an "open-source R package that facilitates writing books and long-form articles/reports with R Markdown". 

Tech doc is a compilation of individual indicator chapters. Each chapter is built using this [template](https://docs.google.com/document/d/1DgAEQmrx4fNCGyQxiNgJgkHORC0dar_tJrB4mtZuQg0/edit) in an Rmarkdown file stored in the 'chapters' folder. The [_bookdown.yml](https://github.com/NOAA-EDAB/tech-doc/blob/master/_bookdown.yml) compiles the chapter .rmds in the desired order. 

Bibliographies developed for each chapter are stored in the 'bibliography' folder in .bib files. References for each chapter should be gathered in bibtex format and then referenced in text using the markdown style. 


### More Resources
- [Minimal example](https://github.com/rstudio/bookdown-demo)
- [bookdown: Authoring books and Techical Documents with Rmarkdown](https://bookdown.org/yihui/bookdown/)
- [bookdown Github](https://github.com/rstudio/bookdown)