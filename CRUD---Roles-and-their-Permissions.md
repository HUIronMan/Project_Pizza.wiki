##CRUD - Create, Read, Update, Delete

[CRUD in Python and MySQL](https://gist.github.com/alessandrocucci/0b939086dd5acebfb185)

#User Permission of Roles
There are five roles in user each with individual permission for certain actions.

###Customer
* Create, Read and Update **Order**
* Create **User**
* Read **Recipes**
* Read **Toppings**
* Read **Invoice**

###Branches
* Read, Update **Order**
* Read, Update **Customer** (example: authenticate, or warning)
* Read **Recipe**
* Read **Toppings**
* Read, Update **Stock**
* Read **Invoice**

###Deliverer
* Read, Update **Order**

###Staff
* Create, Read, Update, Delete **Ingredients**
* Create, Read, Update, Delete **Toppings**
* Create, Read, Update, Delete **Recipes**
* Create, Read, Delete **Stock**
* Read, Update, Delete **Customer User**
* Create, Read, Update, Delete **Branch**
* Create, Read, Update, Delete **Branch User**

###Management
* Create, Read **PDF Export**
* Read **Statistics**
* Read **Invoices**
* Create, Read, Update, Delete **Staff User**

###Actions do create something as well:
* Order Creates **Invoice**
* OrderUpdates **Stock**
* OrderCreates **Length and Costs of Routes**
* Order Updates **Statistics**
* Authenticate Customer Updates **Order Status**

