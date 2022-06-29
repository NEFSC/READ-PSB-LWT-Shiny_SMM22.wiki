These packages will be used throughout the workshop:

`library(shiny); library(shinyjs); library(shinydashboard); library(tidyverse); library(lubridate);
library(leaflet);
library(leaflet.esri);
library(rhandsontable);
library(htmlwidgets);
library(webshot);
library(rmarkdown);
library(knitr)`

You should also install these packages by running the following:

`webshot::install_phantomjs()`

`install.packages('tinytex')`

`tinytex::install_tinytex()`

If you do not get TRUE when you run `tinytex:::is_tinytex()`, then you probably need to run this: `tinytex::install_tinytex(force=TRUE)`. More info on this process and the TinyTex package can be found here: https://yihui.name/tinytex/. Note the difference between tinytex the R package and TinyTeX the LaTeX distribution.