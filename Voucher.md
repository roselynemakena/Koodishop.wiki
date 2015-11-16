# Voucher

### Description
A voucher is created as part of the last digital experience of a shopper. 
The ```Voucher``` model holds attributes describing the voucher entity.
A voucher is described by a 
* unique id: ```_id```
* owner: ```voucher_owner```
* items: ```voucher_items```
* expiry_date: ```voucher_expiry_date```

### Modification
It is created automatically from cart items and can be viewed, modified and destroyed on request

### Connection
* A voucher can be created, viewed and updated by a shopper.
* It is created from the shopper's cart and is sent to the shopper through their contact details. 
* Attached to the voucher is it's expiry date which is what determines the date after which it is invalid
* A shop manager can see all vouchers that are related to his/her shop
* A voucher's items contains a product's id, name, price and shop