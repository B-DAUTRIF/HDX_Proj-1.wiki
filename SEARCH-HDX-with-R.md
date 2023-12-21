# Worksheet for searching in the HDX database

*R_HDX_client_2.Rmd description*

## List of package dependencies :    

The whole project relies on existing codes, developed to communicate with humanitarian data sharing APIs. This script uses the HDX-R package, downloadable from *Github* :

`install.packages("remotes")`                                                                   
`remotes::install_gitlab("dickoa/rhdx")`                                                                   
`library("rhdx")`                                                                   

Many contents and results from APIs are handled with *tidy* functions :            

`install.packages("tidyverse")`                                                                   

Alternatively, install just dplyr:          

`install.packages("dplyr")`                                                                    
`library("dplyr")`                                                                   
`library("purrr")`                                                                   

Specific DATES and TIME management are necessary : 

`library("lubridate")`                                                                   
`install.packages('lubridate')`                                                                   
`install.packages('anytime')`                                                                   
`library('anytime')`                                                                   

Finally, the client must share and manage connection with APIs through web protocols : 

`install.packages("RCurl")`                                                                   
`library("RCurl")`                                                                   

## Configuration 

See [HDX-R manual](https://rdrr.io/github/dickoa/rhdx/) on for more explanations about configuring the HDX-R client. Here is the simple command to build a new HDX configuration (uncomment lines if needed to adapt configuration) : 

`set_rhdx_config(`                                                                   
`   hdx_site = "prod",`                                                                   
`#  hdx_key = NULL,`                                                                   
`   read_only = TRUE,`                                                                   
`#  hdx_config = NULL,`                                                                   
`#  hdx_config_file = NULL,`                                                                   
`#  configuration = NULL`                                                                   
`)`                                                                   

## Search in HDX     

(See "R_HDX_client_1.Rmd")

To query the HDX database, HDX-R client provides the *search_datasets* function ; which gets at the minimum *Keywords*, *filters* and *rows* arguments. 

Example : 

`Keyword = "ebola"`                                            
`res = search_datasets("keyword")`                                               

Multiple "keywords" are possible with *space* separator (syntax : "word_1 word_2 ... word_n")

## Get informations about the pool 

Once the search arguments are passed to the HDX API, a set of results is returned : shaped as a list of special *HDX-dataset* objects. Each *dataset*
containing DATEs (from / to) and TAGs, it is possible to perform a more specific search in the very results of the first query. *HDX-Proj* contains several functions that permit step by step selection with menus and keyboard entries :

## Search in results by **dates**

First extract dates from datasets and present them as a table : 

`temp_date <- lapply(selection,function(x){anydate(get_dataset_date(x))})`   

Each dataset has a *from* and a *to* date : 
                                               
`from_date = lapply(temp_date,function(x){x[1]})`                                                  
`to_date = lapply(temp_date,function(x){anydate(x[2])})`                                                  

Then bind them in a single table : 

`temp_dates = cbind(from_date,to_date)`                                                  

## Search in results by **tag-names**

The **SEARCH_TAGS** function presents all TAGs presents in the whole selection : 

`print(unique(unlist(lapply(res, function(x){get_tags_names(x)}))))`

And then asks user to copy/paste some of those words to restrict the selection : 

`clef_recherche = readline("Enter TAG for selection : \n")`

*at this point, no string ("",'') or separation symbols tolerated*

The choice is here to generate a selection-Boolean-mask regarding TAGs, to use in a "bracket selection" : 

`mask = unlist(lapply(temp,function(x){sum(get_tags_names(x)=="hxl")}))`                                
`temp_selected = y[mask]`                               

###  Function 

1. print a list of TAGs presents in the selection 

2. ask to tape a KEYWORD from the list given

3. return a SUBSET of datasets regarding this TAG

`SEARCH_IN_SELECTION = function(y){`          
`  print(unique(unlist(lapply(y,function(x){get_tags_names(x)}))))`          
`  clef_recherche = readline("Enter TAG for selection : \n")`          
`  mask = unlist(lapply(temp,function(x){sum(get_tags_names(x)==clef_recherche)}))`          
`  temp_selected = y[mask]`          
`  return(temp_selected)`          
`}`               

## Select *datasets* using HDX functions 

*temp* being a list of selected HDX.datasets, we now want to extract informations of it using a *lapply*. This method exposes easily **HDX functions**. Here an example with *get_dataset_date* function :

### Selection by date in results : 

**Get the list of dates (given as CHARACTERE) :**

`temp_date = lapply(temp_selected,function(x){get_dataset_date(x)})`

Gives opportunity for statistic observations by date : 

`hist(table(unlist(temp_date)`

**Each dataset has a [from;to] pattenr. Here are two columns [Min;Max] :**

`min_date_raw = unlist(lapply(temp_date,function(x){print(x[1])}))`  

`max_date_raw = unlist(lapply(temp_date,function(x){print(x[2])}))`