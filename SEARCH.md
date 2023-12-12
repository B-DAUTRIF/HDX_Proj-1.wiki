# Worksheet for searching in the HDX database : 

## Search for words :     

See HDX_SEARCH function in "R_HDX_client_1.Rmd" : 

_temp = HDX_SEARCH()_

or : 

_temp = search_datasets("keyword")_

Where multiple "keywords" can be used, synthax being : "word_1 word_2 ... word_n"

## Get informations about the pool : 

*temp* is a list of selected HDX.datasets. We now want to extract informations about it, using a *lapply* and HDX functions :

_lapply(y,function(x){get_dataset_date(x)})_