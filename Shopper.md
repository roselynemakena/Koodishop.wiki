# Shopper

### Description
The ```Shopper``` model holds attributes describing the shopper entity.
A shop manager is described by a 
* unique id: ```_id```
* name: ```shopper_name```
* email: ```shopper_email```
* phone number: ```shopper_phone_number```
* location: ```shopper_location```

### Modification
A shopper provides these details via a form when checking out and these details can be **viewed**, **updated** and **destroyed** on request. 
A shopper can also create a profile and provide these details via a sign up form

### Connection
* A shopper can view items listed in a shop around his/her location
* A shopper can add items on the list to his/her cart
* A shopper can can view and update cart items on request
* A shopper can view and update a voucher on request
