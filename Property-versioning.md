When person A changes property value, a new version is created and previous version is referenced. If new version already exists (A has already made some changes within same editing session), then that version gets writed over.

Things will get messier, if multiple persons attempt to modify same property. 

Lets define property id=1. We have two editors - persons A and B. Also we have an observer C who is spamming refresh button and following the changes of property:

#### Scenario 1

1. A opens change form for property id=1;
- B opens change form for property id=1;
- A starts editing session for property id=1 (by changing the value), new version id=2 is created. Original is referenced ref_id=1;
- B starts editing session for property id=1 (by changing the value), new version id=3 is created. Original is referenced ref_id=1;
- A commits an edit, create date is added to id=2 and original is marked as deleted (or changed or replaced or whatever). C sees updated version id=2;
- B commits an edit, new version id=3 is created with later create-date. Original is referenced ref_id=1. C sees both updated values? 
- somebody has to resolve the conflict and merge the changes.

That's a mess. Let's try push notifications.

#### Scenario 2
2. A opens change form for property id=1;
- B opens change form for property id=1;
- A starts editing session for property id=1 (by changing the value), new version id=2 is created, original is referenced ref_id=1 and push notification is sent out;
- B cannot start editing session for property id=1, because property is locked until A stops editing;
- A commits an edit, create date is added to id=2 and original is marked as deleted (or changed or replaced or whatever). C sees updated version id=2. Change form for B receives push notification and field for property gets updated to id=2 and lock is removed.

That's a heck of development introducing number of racing and failure scenarios.  

Let's just ignore those rare cases and stick with microscopic risk of overwrited edits until it proves to be a real problem:

#### Scenario 3
1. A opens change form for property id=1;
- B opens change form for property id=1;
- A starts editing session for property id=1 (by changing the value), new version id=2 is created. Original is referenced ref_id=1;
- B starts editing session for property id=1 (by changing the value), new version id=3 is created. Original is referenced ref_id=1;
- A commits an edit, create date is added to id=2 and original is marked as deleted (or changed or replaced or whatever). C sees updated version id=2;
- B commits an edit, new version id=3 is created with later create-date. As original is already marked as updated, replacement value id=2 is retrieved and referenced ref_id=2. C sees updated version id=3.

Now nobody has to resolve any conflict and both updates are visible in property's change log.  
Entity's changelog could be easily compiled by querying properties ordered by create date and joined via ref_id.
