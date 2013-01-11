Allows to query a specific entity using its ID. Returns JSON formated dictionary of entity, or 404 if no matching entity found.

## **Parameters**

### entity_id  
**int**  
required  
*ID of the desired entity*

### only_public  
**boolean** (true|false)  
default: false   
*If true, seeks entity only among the entities that are public and have a public property assigned.*

### full_definition  
**boolean** (true|false)  
default: false   
*If true, returns an entity with all the possible properties and fields, even the empty ones.*

### session_key  
**string**  
default: none   
*Allows to query entities that are accessible to logged in user. If missing, behaves the same was as if only_public was true.*