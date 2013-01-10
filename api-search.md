## **Allows to search for entities based on keywords, entity type and data property.**

## **Parameters**

### **Optional**

***
**name** : full_info  
**type** : boolean (true|false)  
**default** : false  
  
**description** : when set to true, method returns all available fields and properties, by default returns only the following fields per entity:  
* entity_id
* displayname
* displayinfo
* displaypicture
* displaytable

***
**name** : search  
**type** : string (potentially many words separated by space or %20 in query)  
**default** : none  
  
**description** : returns only entities with properties that (string_)value contains all the provided words

***
**name** : entity_definition_keyname  
**type** : string (allowed values can be gained via get_allowed_children method)  
**default** : none  
  
**description** : returns only entities which are of given type

***
**name** : dataproperty  
**type** : string (allowed values can be parsed from get_entity_property method)  
**default** : none  
  
**description** : returns only entities that have property with given dataproperty  
                  dataproperty is a generalisation for property definitions(aka types)  

                  both property definitions book-title and workbook-title share a common dataproperty title  

***
**name** : limit  
**type** : int  
**default** : none (unlimited)  
  
**description** : specifies maximum number of entities returned

***
**name** : full_definition    
**type** : boolean (true|false)  
**default** : false  
  
**description** : if true, returns all the possible fields, including empty ones

***
**name** : only_public    
**type** : boolean (true|false)  
**default** : false  
  
**description** : if true, returns only the entities which are set to public and which have property that is public  
properties can not be explicitly made public - properties are public if their definitions are set to public 

whether a definition is set to public is strictly dependent on domain

to know which properties are public for an entity, get_entity_properties method can be used to get both property_definition_keyname and property_public

***
**name** : session_key   
**type** : string  
**default** : none 
  
**description** : authenticates user by looking up the session_key from session-user table  
to get session_key, get_session method must be used  

if missing, behaves the same was as if only_public was true
***

## **Returns**

**condition** : no matching entities  
**output** : HTTP status code 404  

***
**condition** : full_info == false  
**output** :   

[{'id':val1,'displayname':val2,'displayinfo':val3,'displaypicture':val4,'displaytable':val5},  
...,  
{'id':valx,'displayname':valy,'displayinfo':valz,'displaypicture':valv,'displaytable':valw}]  

***
**condition** : none above  
**output** :  

[{entity1_fields},...,{entityN_fields}]
