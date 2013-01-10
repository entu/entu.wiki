## **Creates new entity.**

## **Parameters**

### **Required**

**name** : entity_definition_keyname  
**type** : string  
**default** : none  
  
**description** : type of the created entity  

***  

**name** : session_key  
**type** : string  
**default** : none  
  
**description** : links created entity to the user resolved from the session  

***

### **Optional**

**name** : parent_entity_id  
**type** : int  
**default** : none  
  
**description** : propagates rights, properties and relations from the specified parent entity  

if parent_entity_id is missing, **entity can be created but not queried** in the future since current API does not allow assigning relations

***
**name** : public  
**type** : boolean (true|false)  
**default** : false  
  
**description** : if true, entity can be viewed by everyone if it also has a public property assigned to it  

***

## **Returns**

**condition** : entity_definition_keyname missing  
**output** : HTTP status code 400  

***
**condition** : user with given session_key missing   
**output** : HTTP status code 401  

***
**condition** : none above   
**output** : {'entity_id':$entity_id}  
