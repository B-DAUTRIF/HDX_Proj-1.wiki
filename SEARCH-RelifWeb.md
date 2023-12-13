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

### Make a REQUEST to the ReliefWeb API specifying the TYPE of document corresponding to specific ENDPOINT : 

Get to the API as URL : 

`req = request("https://api.reliefweb.int/v1/")`

Add ENDPOINT to URL : 

`req = req_url_path_append(req, endpoints[var_endpoint])`

As requested, add your APP_NAME (most useful for concatenation by the way) : 

`req$url = paste0(req$url,"?appname=R_HDX_client_2")`

### Function 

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

### Summarizing results : 

Depending on END_POINTS, structure of results are different (eg. "title" for REPORTS while "name" for DISASTERS). This function summarizes results : 

`res_summary <- function(res, field, lim = 100){`
`# - input : { Resultat after JSon extract [res] ; The field to print in final list [field]}`
`# - output : a list of fields from objects extracted by [res]`             
`fields = c(`             
    `"title", # reports`             
    `"name" # disasters`             
    `# "countries",`             
    `# "jobs",`             
    `# "training",`             
    `# "sources",`             
    `# "blog",`             
    `# "book",`             
    `# "references"`             
  `)`             
`eval(parse(text = paste("`             
`for(i in seq(1,lim)){`             
`print(res$data[i][[1]]$fields$",fields[field],")}",sep="")))`             
`}`             

### Get ARGUMENTS, perform the REQUEST and EXTRACT the JSON : 

Perform a request that covers multi-arguments and operators :

`# Perform a request that covers multi-arguments and operators :`                            
`param_call_2 <- function(endpoint = 1, limit = NULL,field=NULL,value=NULL,operator=NULL){`                            
                              
  `# First call a request on the Relief Web aPI :`                            
  `req = req_call(endpoint)`                            
                              
  `# limit argument (if not given in arg. se limit in IF method) :`                            
  `if (is.null(limit) == TRUE | is.numeric(limit) == TRUE) {`                            
    `limit1 <-`                            
      `ifelse(is.null(limit) == TRUE,`                            
             `"&limit=100",`                            
             `paste0("&limit=", limit))`                            
  `} else{`                            
    `stop(`                            
      `"The argument 'limit' requires a NULL or numeric value.",`                            
      `call. = FALSE`                            
    `)`                            
  `}`                            
  `# In this version, VALUES and FIELDS are PAIRED : meaning it MUST be passed as TWO VECTORS of the same size (see example) :`                            
  `values = c()`                            
  `for(i in seq(1,length(value))){`                            
    `if(!is.null(field[i])){`                            
      `values = append(values, capture.output(cat("query[fields][]=",field[i],sep = "")))`                            
    `}`                            
    `if(!is.null(value[i])){`                            
      `values = append(values, capture.output(cat("query[value]=",value[i],sep = "")))`                            
    `}`                            
  `}`                            
  `# OPERATOR is to be given only once : `                            
  `if(!is.null(operator)){`                            
      `operator = capture.output(cat("query[operator]=",operator,sep = ""))`                            
  `}`                            
  `# get the API-URL for Relief Web and ADD LIMIT :`                            
  `kickstart = paste0(req$url,limit1)`                            
  `# Depending on args, ADD PARAMETERS to request :`                            
  `# - each arg MUST be separated by a "&"`                            
  `if(!is.null(values)){`                            
    `temp = capture.output(cat(values,sep = "&"))`                            
    `temp = capture.output(cat(temp,operator,sep = "&"))`                            
    `temp = capture.output(cat("&",temp,sep = ""))`                            
    `temp = capture.output(cat(kickstart,temp,sep=""))`                            
  `}else{`                            
    `temp=Kick`                            
  `}`                            
  `# Print URL for debugging :`                            
  `print(temp)`                                                        
  `# Perform request :`                            
  `request = request(temp)`                            
  `resp = req_perform(request)`                            
  `# Extract JSON :`                            
  `res = resp_body_json(resp)`                                                        
  `# Print infos : `                            
  `print("for :")`                            
  `print(res$href)`                                                                                    
  `print("had :")`                            
  `print(res$totalCount)`                            
  `print("got :")`                            
  `print(res$count)`                            

  `# Print summary by types : `                            
  `# - endpoint = 1 -> reports -> title`                            
  `# - endpoint = 2 -> disasters -> name`                            
  `# if(endpoint==1){`                            
  `# print(unlist(lapply(res$data,function(x){x$fields$title})))`                            
  `# }else if(endpoint==2){`                                                        
  `# print(unlist(lapply(res$data,function(x){x$fields$name})))`                            
  `# }`                                                        
  `print(res_summary(res,field = endpoint,lim = limit))`                            
  `return(res)`                            
`}`                                                        