This script installs from the *"configuration shunk"* the *"httr2"* package.

 All interogations of the HDX database relies on it. For more informations, see :    

[HTTR2 - R package ](https://httr2.r-lib.org/)

[HTTR2 on CRAN](https://cran.r-project.org/web/packages/httr2/)

URL of the reliefWeb API :

[ReliefWeb API](https://apidoc.rwlabs.org/)

### Packages installation

`install.packages("httr2")`

`install.packages("rjson")`

`Load the package required to http protocole management.`

`library("httr2")`

### Load the package required to read JSON files.

`library("rjson")`

### Variables definition :

An *"endpoint"* must be chosen to define the type of documents to search in. *"parameters"* are given in two vectors : [FIELD] and [VALUE] of the same length.      

For more information on parameters, see [API documentation]("https://apidoc.rwlabs.org/parameters")

### Client is composed of 3 functions :    

**Make a REQUEST to the ReliefWeb API specifying the TYPE of document corresponding to specific ENDPOINT** : 

Get to the API as URL : 

`req = request("https://api.reliefweb.int/v1/")`

Add ENDPOINT to URL : 

`req = req_url_path_append(req, endpoints[var_endpoint])`

As requested, add your APP_NAME (most useful for concatenation by the way) : 

`req$url = paste0(req$url,"?appname=R_HDX_client_2")`

## Function 

`req_call <- function(var_endpoint){`             
  `endpoints = c(`             
    `"reports",`             
    `"disasters",`             
    `"countries",`             
    `"jobs",`             
    `"training",`             
    `"sources",`             
    `"blog",`             
    `"book",`                          
    `"references"`             
  `)`             
  `req = request("https://api.reliefweb.int/v1/")`             
  `req = req_url_path_append(req, endpoints[var_endpoint])`             
  `req$url = paste0(req$url,"?appname=R_HDX_client_2")`             
               
  `return(req)`             
`}`             