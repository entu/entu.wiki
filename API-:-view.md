## **Allows to query a specific entity using its ID.**

## **Parameters**

### **Required**

**name** : entity_id  
**type** : int 
**default** : none  
  
**description** : ID of the desired entity  

***

### **Optional**

**name** : only_public  
**type** : boolean (true|false)  
**default** : false  
  
**description** : if true, seeks entity only among the entities that are public and have a public property assigned  

***
**name** : full_definition  
**type** : boolean (true|false)  
**default** : false  
  
**description** : if true, returns an entity with all the possible properties and fields, even the empty ones  

***
**name** : session_key  
**type** : string   
**default** : none  
  
**description** : allows to query entities that are linked to the user the session_key's session references  
if missing, behaves the same was as if only_public was true

***

## **Returns**

**condition** : no matching entity  
**output** : HTTP status code 404  

***
**condition** : entity_id missing  
**output** : HTTP status code 400

***
**condition** : none above  
**output** : {entity_fields}  
