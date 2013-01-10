## **Allows to log out user by invalidating the session key.**

## **Parameters**

### **Required**

**name** : session_key  
**type** : string  
**default** : none  
  
**description** : used to identify session to be invalidated

***

## **Returns**

**condition** : session_key missing  
**output** : HTTP status code 401

***
**condition** : session_key does not match any sessions  
**output** : HTTP status code 500

***
**condition** : successfully logged out  
**output** : HTTP status code 200