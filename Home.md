**Relation Chain View PCF**
<br/>
A control to show information from related record chains connected through lookup fields
<br/>
![image](https://user-images.githubusercontent.com/13801775/185634720-7606e3df-9d2b-432d-ac2c-266f18905e8b.png)
<br/>
<br/>
**Example Config**
<br/>
The current record has to be set as active
<br/>
<br/>
[
{ "active":0, "stage":0, "entname":"dev_basecomplex", "fields":[{"name":"dev_name", "type":"string"}], "lookupfields":["dev_superproductid"] },
{ "active":0, "stage":1, "entname":"dev_superproduct", "fields":[{"name":"dev_name", "type":"string"}], "lookupfields":["dev_complexcomponentid", "dev_specialcomponentid"] },
{ "active":1, "stage":2, "entname":"dev_complexcomponent", "fields":[{"name":"dev_name", "type":"string"}], "lookupfields":["dev_component1id", "dev_component2id"] },
{ "active":0, "stage":2, "entname":"dev_specialcomponent", "fields":[{"name":"dev_name", "type":"string"}], "lookupfields":[] },
{ "active":0, "stage":3, "entname":"dev_customcomponent", "fields":[{"name":"dev_name", "type":"string"}], "lookupfields":["dev_product1id","dev_product2id"] },
{ "active":0, "stage":4, "entname":"product", "fields":[{"name":"name", "type":"string"}], "lookupfields":[] }
]