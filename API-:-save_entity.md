Creates new entity. Returns entity_id as JSON dictionary.

## **Parameters**

### entity_definition_keyname  
**string**  
required  
*Type of the created entity.*

### parent_entity_id  
**int**  
default: none   
*Creates child entity of the specified parent entity.*

### public  
**boolean** (true|false)  
default: false   
*If true, entity can be viewed by everyone if it also has a public property assigned to it.*

### session_key  
**string**  
required   
*Links created entity to the user resolved from the session.*