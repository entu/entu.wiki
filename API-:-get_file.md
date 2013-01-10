## **Allows to query a specific entity using its ID.**

## **Parameters**

### **Required**

**name** : file_id  
**type** : int 
**default** : none  
  
**description** : ID of the desired file  

file_id can be gained from property's value_file field

***

## **Returns**

**condition** : file_id missing  
**output** : HTTP status code 400

***
**condition** : file with given id missing  
**output** : HTTP status code 404

***
**condition** : none above  
**output** : file
