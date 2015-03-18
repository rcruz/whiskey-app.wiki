RBAC will be used to implement permission handling.

* Users can have many Roles
* Roles can have many Permissions

Tables
* Users
* UserRoles
* Roles
* RolePermissions
* Permissions 

Each resource must be permission-checked upon access.

### Access Rules

* Users
 * CR for Role:User
 * U for Role:User if own user
 * CRUD for Role:Admin
* Drinks
 * CRU for Role:User
 * CRUD for Role:Admin
* DrinkReviews
 * CRU for Role:User
 * D for Role:User if own review
 * CRUD for Role:Admin
 
### Resources
https://github.com/ForbesLindesay/connect-roles