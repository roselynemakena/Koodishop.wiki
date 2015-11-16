# Shop Manager

### Description
The ```shop_manager``` model holds attributes describing the shop manager entity.
A shop manager is described by a 
* unique id: ```_id```
* name: ```shop_manager_name```
* picture: ```shop_manager_picture```

### Modification
The shop manager provides these details via a form on signing up and these details can be **viewed**, **updated** and **destroyed** on request. 

### Connection
* Each shop must have **at least one** shop manager
* A shop manager is responsible for **adding** items that the shop needs to clear out and **removing** those that have already been sold at the shop


