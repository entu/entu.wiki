
## **Provides allowed child-entities for the given entity**

## **Parameters**

### **Required**

**name** : entity_id  
**type** : int 
**default** : none  
  
**description** : ID of the entity whose child-entities are desired  

***

## **Returns**

**condition** : entity_id missing  
**output** : HTTP status code 400

**condition** : given entity has no allowed children 
**output** : HTTP status code 404

**condition** : none above  
**output** :  
            [{"keyname":$keyname,"label":$label,"label_plural":$label_plural,"description":$description,"menugroup":$menugroup},...]
