# biOMICS

## Developing with Rstudio
##### 1 -  [configuring Rstudio with git repo](https://support.rstudio.com/hc/en-us/articles/200532077-Version-Control-with-Git-and-SVN)  #####

### Tools that will be used in our project ###

* devtools - An essential suite of tools for turning your code into an R package.
* testthat - testthat provides an easy way to write unit tests for your code projects.
* roxygen2 - A quick way to document your R packages. roxygen2 turns inline code comments into documentation pages and builds a package namespace.
* Test coverage: https://github.com/MangoTheCat/testCoverage
* knitr - creating [vignettes](http://r-pkgs.had.co.nz/vignettes.html)
* shiny - UI [Tutorial](http://shiny.rstudio.com/)
* lint -  [Tutorial](http://cran.r-project.org/web/packages/lint/lint.pdf)
* shinydashboard -  [Tutorial](http://rstudio.github.io/shinydashboard/)
* XML-  [Tutorial](http://cran.r-project.org/web/packages/XML/index.html)
* reutils-  [Tutorial](http://cran.r-project.org/web/packages/reutils/index.html)
* downloader -  [Tutorial](http://cran.r-project.org/web/packages/downloader/index.html)
* dataTable -   [Tutorial](http://rstudio.github.io/DT/)

## Installing packages necessary for the project
```R
install.packages("devtools")
install.packages("testthat")
devtools::install_github("MangoTheCat/testCoverage")
install.packages("roxygen2")
install.packages("rmarkdown")
install.packages("knitr")
install.packages("RCurl")
install.packages("shiny")
install.packages("rjson")
install.packages("lintr")
install.packages("lint")
install.packages("reutils")
install.packages("downloader")
install.packages("XML")
install.packages(c("GGally","GenomicRanges","parallel")
devtools::install_github("rstudio/shinydashboard")
devtools::install_github("rstudio/DT")
source("http://bioconductor.org/biocLite.R")
biocLite("GenomicRanges")
biocLite("biomaRt")
biocLite("rols")
biocLite("BiocCheck")
biocLite("IRanges")

```

## Executing coverage script test
```R
source('~/R/coverage.R') 
```

## Useful commands
```R
devtools::build() # build package
devtools::test() # execute unit test
devtools::check() # verify if package respect rules
devtools::use_vignette(name)
lint(file = ".", style = lint.style, recurse = TRUE, text = NULL) # verify style
```

## File structure
* R - main R code
* inst/app - shiny UI code
* tests - Has testthat folder with unit tests and testthat.R calling tests to be executed
* man - manual pages created by rdoxygen2
* R/coverage - all output created by testcoverage 
* vignettes - contains package vignette - Detailed document about the package 