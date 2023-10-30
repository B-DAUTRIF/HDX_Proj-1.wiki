[HDX_Proj-1](https://github.com/Ben-zie/HDX_Proj-1/tree/main)
(Set of scripts to work with the "[Humanitarian Data eXchange](https://data.humdata.org/ "HDX Main page")" API)
---
By Benjamin DAUTRIF    
Start date : 10/26/2023  

[HDX_Proj-1](https://github.com/Ben-zie/HDX_Proj-1/tree/main)
(Set of scripts to work with the "[Humanitarian Data eXchange](https://data.humdata.org/ "HDX Main page")" API)
---
By Benjamin DAUTRIF    
Start date : 10/26/2023  


# For RELIEFWEB API :    

## Liste des DISASTERS :     

```{r DISASTERS, echo=TRUE}
## Simple request to get the list [Disasters_names] :

x=request("https://api.reliefweb.int/v1/references/disaster-types/")
y=req_perform(x)
w_1=resp_body_json(y)

disaster_list = c()
for(i in seq(1,length(w_1$data))){
  disaster_list=append(disaster_list, pluck(w_1$data,i,3,2))
}
disaster_list
```
Disaster types in HDX-API:

c("Insect Infestation","Mud Slide","Tsunami",
 "Cold Wave","Complex Emergency","Fire",
 "Other","Heat Wave","Extratropical Cyclone",
 "Drought","Epidemic","Earthquake",
 "Flash Flood","Technological Disaster" "Volcano",
 "Storm Surge","Snow Avalanche","Land Slide",
 "Severe Local Storm","Wild Fire","Tropical Cyclone",
 "Flood")  

# Liste des ORGANISATIONS : 

```{r ORGANISATIONS, echo=TRUE}
# Simple request to get the list [Disasters_names] :

x=request("https://api.reliefweb.int/v1/references/organization-types/")
y=req_perform(x)
w_2=resp_body_json(y)

organisation_list = c()
for(i in seq(1,length(w_2$data))){
  organisation_list=append(organisation_list, pluck(w_2$data,i,3,2))
}
organisation_list
```

Organisation types in HDX-API :

c("Red Cross/Red Crescent Movement","Non-governmental Organization","International Organization","Academic and Research Institution","Other","Media","Government")