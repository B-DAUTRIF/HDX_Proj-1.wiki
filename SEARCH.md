# Worksheet for searching in the HDX database

## Search for words     

See HDX_SEARCH function in "R_HDX_client_1.Rmd" : 

_temp = HDX_SEARCH()_

or : 

_temp = search_datasets("keyword")_

Where multiple "keywords" can be used, synthax being : "word_1 word_2 ... word_n"

## Get informations about the pool 

## Search in results by tag-names 

We can view *tag-names* presents in the whole selection : 

_unique(unlist(lapply(y,function(x){get_tags_names(x)})))_

And then generate a selection-mask for selection regarding specific tags : 

_mask = unlist(lapply(temp,function(x){sum(get_tags_names(x)=="hxl")}))_

And then get *datasets* in *selection* : 

_temp_selected = y[mask]_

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

_hist(table(unlist(temp_date)_

**Each dataset has a [from;to] pattenr. Here are two columns [Min;Max] :**

`min_date_raw = unlist(lapply(temp_date,function(x){print(x[1])}))`  

`max_date_raw = unlist(lapply(temp_date,function(x){print(x[2])}))`