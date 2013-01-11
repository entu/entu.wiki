Allows to search for entities based on keywords, entity type and data property. Returns JSON formated list of entities, or 404 if no matching entities found.

## **Parameters**

### full_info
**boolean** (true|false)  
default: false  
*When set to true, method returns all available fields and properties, by default returns only the following fields per entity: entity_id, displayname, displayinfo, displaypicture, displaytable.*


### search  
**string** (potentially many words separated by space or %20 in query)  
default: none  
*Returns only entities with properties that (string_)value contains all the provided words.*


### entity_definition_keyname  
**string** (allowed values can be gained via get_allowed_children method)  
default: none  
*Returns only entities which are of given type.*

### dataproperty  
**string** (allowed values can be parsed from get_entity_property method)  
default: none  
*Returns only entities that have property with given dataproperty. Dataproperty is a generalisation for property definitions(aka types). Both property definitions book-title and workbook-title share a common dataproperty title.*

### limit  
**int**  
default: none (unlimited)  
*Specifies maximum number of entities returned.*

### full_definition 
**boolean** (true|false)  
default: false  
*If true, returns all the possible fields, including empty ones.*

### only_public 
**boolean** (true|false)  
default: false  
*If true, returns only the entities which are set to public and which have property that is public  
properties can not be explicitly made public - properties are public if their definitions are set to public. Whether a definition is set to public is strictly dependent on domain. To know which properties are public for an entity, get_entity_properties method can be used to get both property_definition_keyname and property_public.*

### session_key
**string**  
default: none  
*Authenticates user by looking up the session_key from session-user table. To get session_key, get_session method must be used. if missing, behaves the same was as if only_public was true.*   