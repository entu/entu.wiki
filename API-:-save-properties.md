## **Allows to modify/add one or more properties.**

## **Parameters**

### **Required**

**name** : session_key  
**type** : string  
**default** : none  
  
**description** : used to resolve user from session  

***

**name** : properties  
**type** : [object list in JSON-format](https://github.com/entuapi/entu/wiki/properties_format)  
**default** : none  
  
**description** : holds potentially a list of new properties/property modifications 

***

## **Returns**

**condition** : provided session_key can not be resolved into user  
**output** : HTTP status code 401

***
**condition** : provided JSON-format list contains no objects  
**output** : HTTP status code 400

***
**condition** : any of JSON-format list's object does not meet the [required fields condition](https://github.com/entuapi/entu/wiki/properties_format)  
**output** : HTTP status code 400

***
**condition** : no properties were added/modified  
**output** : HTTP status code 404

***
**condition** : JSON-format list is of incorrect syntax and internal server error occurs  
**output** : HTTP status code 404

***
**condition** : none above  
**output** : [$property_id1,...,$property_idN]
