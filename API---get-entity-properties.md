## **Queries all possible properties that the referenced entity definition can possess.**

## **Parameters**

### **Required**

**name** : entity_definition_keyname  
**type** : string 
**default** : none  
  
**description** : returns allowed properties for the referenced entity definition

***

## **Returns**

**condition** : entity_definition_keyname missing  
**output** : HTTP status code 400  

***
**condition** : no properties for specified entity definition  
**output** : HTTP status code 404  

***
**condition** : none above  
**output** : [{property1_fields},...,{propertyN_fields}]  
