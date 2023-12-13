This script installs from the *"configuration shunk"* the *"httr2"* package.

 All interogations of the HDX database relies on it. For more informations, see :    

[HTTR2 - R package ](https://httr2.r-lib.org/)

[HTTR2 on CRAN](https://cran.r-project.org/web/packages/httr2/)

URL of the reliefWeb API :

[ReliefWeb API](https://apidoc.rwlabs.org/)

`# Packages installation `

`# install.packages("httr2")`

`# install.packages("rjson")`

`# Load the package required to http protocole management.`

`library("httr2")`

`# Load the package required to read JSON files.`

`library("rjson")`

# Variables definition :

An *"endpoint"* must be chosen to define the type of documents to search in. *"parameters"* are given in two vectors : [FIELD] and [VALUE] of the same length.      

For more information on parameters, see [API documentation]("https://apidoc.rwlabs.org/parameters")

## The client is composed of 3 functions :    

**1st** one calls for the API url and defines the *"endpoint"* :