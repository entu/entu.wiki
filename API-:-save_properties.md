Allows to modify/add one or more properties. Returns property_id's as JSON list.

## Parameters

### properties  
**json** (list of property dictionaries - see below)  
required  
*Holds potentially a list of new properties/property modifications.*

### session_key  
**string**  
required   
*Links changed/created properties to the user resolved from the session.*

## Property dictionary fields

### entity_id  
**int**  
default: none  
*Refers to entity whose property is being modified.*  

### property_definition_keyname  
**string**   
default: none  
*Type of property (to be created, most likely). Not required if _property_id_ exists.*  

### property_id  
**int**   
default: none  
*ID of the altered property. Not required if _property_definition_keyname_ exists.*  

### value  
default: none  
*Value of the property.*  


### file  
**binary**   
default: none   
*Name under which a binary file was uploaded, e.g. if HTML file upload form was used, then value of the 'name' tag of the input field.*