This script installs from the *"configuration shunk"* the *"httr2"* package.

 All interogations of the HDX database relies on it. For more informations, see :    

[HTTR2 - R package ](https://httr2.r-lib.org/)

[HTTR2 on CRAN](https://cran.r-project.org/web/packages/httr2/)

URL of the reliefWeb API :

[ReliefWeb API](https://apidoc.rwlabs.org/)

## Source code :            

[R_Relief-web-API_client_2](https://github.com/Ben-zie/HDX_Proj-1/blob/main/R_Relief-web-API_client_2.Rmd)

## Packages installation

`install.packages("httr2")`

`install.packages("rjson")`

`Load the package required to http protocole management.`

### Load the package required to use HTTP protocol

`library("httr2")`

### Load the package required to read JSON files

`library("rjson")`

## 1. ENDPOINT definition :

An *"endpoint"* must be chosen to define the type of documents to search in. *"parameters"* are given in two vectors : [FIELD] and [VALUE] of the same length. For more information on parameters, see [API documentation]("https://apidoc.rwlabs.org/parameters"). **Client is composed of 3 functions** for the 3 steps :               

### Make a REQUEST 

To the ReliefWeb API specifying the TYPE of document corresponding to specific ENDPOINT : 

- Get to the API as URL : 

`req = request("https://api.reliefweb.int/v1/")`

- Add ENDPOINT to URL : 

`req = req_url_path_append(req, endpoints[var_endpoint])`

- As requested, add your APP_NAME (most useful for concatenation by the way) : 

`req$url = paste0(req$url,"?appname=R_HDX_client_2")`



## 2. Summarizing results : 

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

## 3. Get ARGUMENTS, perform the REQUEST and EXTRACT the JSON : 

Perform a request that covers multi-arguments and operators :                             
`param_call_2 <- function(endpoint = 1, limit = NULL,field=NULL,value=NULL,operator=NULL){`                            
                              
First call a request on the Relief Web aPI :                            
  `req = req_call(endpoint)`                            
                              
Then construct URL for arguments : 
- limit argument (if not given in arg. see limit in IF method) :                             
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
- **In this version, VALUES and FIELDS are PAIRED : meaning it MUST be passed as TWO VECTORS of the same size (see example) :**                             
  `values = c()`                            
  `for(i in seq(1,length(value))){`                            
    `if(!is.null(field[i])){`                            
      `values = append(values, capture.output(cat("query[fields][]=",field[i],sep = "")))`                            
    `}`                            
    `if(!is.null(value[i])){`                            
      `values = append(values, capture.output(cat("query[value]=",value[i],sep = "")))`                            
    `}`                            
  `}`                            
- OPERATOR is to be given only once, thus a single variable :                             
  `if(!is.null(operator)){`                            
      `operator = capture.output(cat("query[operator]=",operator,sep = ""))`                            
  `}`         
                 
## Make URL 
Get the API-URL for Relief Web and ADD LIMIT :                            
  `kickstart = paste0(req$url,limit1)`                            
Depending on args, ADD PARAMETERS to request :                             
each arg MUST be separated by a "&"                            
  `if(!is.null(values)){`                            
    `temp = capture.output(cat(values,sep = "&"))`                            
    `temp = capture.output(cat(temp,operator,sep = "&"))`                            
    `temp = capture.output(cat("&",temp,sep = ""))`                            
    `temp = capture.output(cat(kickstart,temp,sep=""))`                            
  `}else{`                            
    `temp=Kick`                            
  `}`                            
Print URL for debugging :                             
  `print(temp)`                                                        
### Perform request :                             
  `request = request(temp)`                            
  `resp = req_perform(request)`                            
### **Extract JSON** :                             
  `res = resp_body_json(resp)`                                                        
### Print infos :                             
  `print("for :")`                            
  `print(res$href)`                                                                                    
  `print("had :")`                            
  `print(res$totalCount)`                            
  `print("got :")`                            
  `print(res$count)`                            

## Print summary by types :                             
- endpoint = 1 -> reports -> title                            
- endpoint = 2 -> disasters -> name                                                                               
  `print(res_summary(res,field = endpoint,lim = limit))`                            
  `return(res)`                            
`}`         

## 4. Get items on results, visit Web-Page, download

This function is a "last step" function, that gives choice in results and exposes links to Web-Pages : 

`GRAB_SEARCH = function(res) {`                                        

Takes a result pool to print a summary (in the "title" or "name" depending on type :

`  title_list = lapply(res$data, function(x) {`                                        
`    print(x$fields)`                                        
`  })`                                        

Print the list as a summary to choose items :
`  print(title_list)`                           
             
Invite to choose :                              
- specific resource :                              
`  y = as.numeric(readline("Choose ressource to view on web : \n"))`                              

- specific field (see.....) :                              
`  field = readline("Choose a field to view : \n")`                              

- optional link to the web-page
`  web_page = readline("Do you want to open web-page (Y/N) : \n")`                              
                                
  `item = eval(parse(text = paste0("res$data[[", y, "]]$", field)))`                              
                                
  `if (web_page == "Y" |`                              
      `web_page == "y") {`                              
    `web_page_url = capture.output(cat(`                              
      `"http://reliefweb.int/taxonomy/term/",`                              
      `res$data[[y]]$id,`                              
      `sep =`                              
        `""`                              
    `))`                              
    `browseURL(url = web_page_url)`                              
  `}`                              
Return chosen item                                
  `return(item)`                              
`}`                              

## Functions

### Function 1 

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

### Function 2

`res_summary <- function(res, field, lim = 100){`                                                      
`fields = c(`                                                      
    `"title", # reports`                                                      
    `"name", # disasters`                                                      
    `"name", # "countries",`                                                      
    `"title", # "jobs",`                                                      
    `"title", # "training",`                                                      
    `"name", # "sources",`                                                      
    `"title", # "blog",`                                                      
    `"title" # "book",`                                                      
  `)`                                                      
`eval(parse(text = paste("`                                                      
`for(i in seq(1,lim)){`                                                      
`print(res$data[i][[1]]$fields$",fields[field],")}",sep="")))`                                                      
`}`                                                      

### Function 3 :                                                                                    
                                                                                   
`param_call_2 <- function(endpoint = 1, limit = NULL,field=NULL,value=NULL,date.start=NULL,date.end=NULL,operator=NULL){`                                                                                   
                                                                                     
  `req = req_call(endpoint)`                                                                                   
                                                                                     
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
                                                                                   
  `values = c()`                                                                                   
  `for(i in seq(1,length(value))){`                                                                                   
    `if(!is.null(field[i])){`                                                                                   
      `values = append(values, capture.output(cat("query[fields][]=",field[i],sep = "")))`                                                                                   
    `}`                                                                                   
    `if(!is.null(value[i])){`                                                                                   
      `values = append(values, capture.output(cat("query[value]=",value[i],sep = "")))`                                                                                   
    `}`                                                                                   
  `}`                                                                                   
                                                                                   
  `if(!is.null(operator)){`                                                                                   
      `operator = capture.output(cat("query[operator]=",operator,sep = ""))`                                                                                   
  `}`                                                                                   
                                                                                     
  `if (is.null(date.start) == TRUE |`                                                                                   
      `is.character(date.start) == TRUE) {`                                                                                   
    `date.start1 <- ifelse(`                                                                                   
      `is.null(date.start) == TRUE,`                                                                                   
      `"",`                                                                                   
      `paste0(`                                                                                   
        `"&filter[field]=date&filter[value][from]=",`                                                                                   
        `date.start,`                                                                                   
        `"T00:00:00%2B00:00"`                                                                                   
      `)`                                                                                   
    `)`                                                                                   
  `} else{`                                                                                   
    `stop(`                                                                                   
      `"The argument 'date.start' must be set to NULL (no restriction on sample start date) or`                                                                                   
                                `requires a character string in the format 'yyyy-mm-dd'.",`                                                                                   
      `call. = FALSE`                                                                                   
    `)`                                                                                   
  `}`                                                                                   
                                                                                     
  `if (is.null(date.end) == TRUE | is.character(date.end) == TRUE) {`                                                                                   
    `date.end1 <- ifelse(`                                                                                   
      `is.null(date.end) == TRUE,`                                                                                   
      `"",`                                                                                   
      `paste0(`                                                                                   
        `"&filter[field]=date&filter[value][to]=",`                                                                                   
        `date.end,`                                                                                   
        `"T00:00:00%2B00:00"`                                                                                   
      `)`                                                                                   
    `)`                                                                                   
  `} else{`                                                                                   
    `stop(`                                                                                   
      `"The argument 'date.end' must be set to NULL (no restriction on sample end date) or`                                                                                   
                              `requires a character string in the format 'yyyy-mm-dd'.",`                                                                                   
      `call. = FALSE`                                                                                   
    `)`                                                                                   
  `}`                                                                                   
  `print(date.end1)`                                                                                   
  `kickstart = paste0(req$url,limit1)`                                                                                   
  `kickstart = paste0(kickstart,date.start1)`                                                                                   
  `kickstart = paste0(kickstart,date.end1)`                                                                                   
  `if(!is.null(values)){`                                                                                   
    `temp = capture.output(cat(values,sep = "&"))`                                                                                   
    `temp = capture.output(cat(temp,operator,sep = "&"))`                                                                                   
    `temp = capture.output(cat("&",temp,sep = ""))`                                                                                   
    `temp = capture.output(cat(kickstart,temp,sep=""))`                                                                                   
  `}else{`                                                                                   
    `temp=Kick`                                                                                   
  `}`                                                                                   
  `print(temp)`                                                                                   
  `request = request(temp)`                                                                                   
  `resp = req_perform(request)`                                                                                   
  `res = resp_body_json(resp)`                                                                                   
  `print("for :")`                                                                                   
  `print(res$href)`                                                                                   
  `print("had :")`                                                                                   
  `print(res$totalCount)`                                                                                   
  `print("got :")`                                                                                   
  `print(res$count)`                                                                                   
  `print(res_summary(res,field = endpoint,lim = limit))`                                                                                   
  `return(res)`                                                                                   
`}`                                                                                   

### Function 4 

`GRAB_SEARCH = function(res) {`                                                                        
  `title_list = lapply(res$data, function(x) {`                                                                        
    `print(x$fields)`                                                                        
  `})`                                                                        
  `print(title_list)`                                                                        
  `y = as.numeric(readline("Choose ressource to view on web : \n"))`                                                                        
  `field = readline("Choose a field to view : \n")`                                                                        
  `web_page = readline("Do you want to open web-page (Y/N) : \n")`
  `item = eval(parse(text = paste0("res$data[[", y, "]]$", field)))`                                                                                                                                                
                                                                                                                                                  
  `if (web_page == "Y" |web_page == "y") {`                                                                        
    `web_page_url = capture.output(cat(`                                                                        
      `"http://reliefweb.int/taxonomy/term/",`                                                                        
      `res$data[[y]]$id,`                                                                        
      `sep =`                                                                        
        `""`                                                                        
    `))`                                                                        
    `browseURL(url = web_page_url)`                                                                        
  `}`                                                                        
  `return(item)`                                                                        
`}`                                                                        
