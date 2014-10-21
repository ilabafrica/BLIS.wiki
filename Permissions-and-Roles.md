Permissions and roles prevent certain users from doing certain things. Entrust is a package that helps with this. 

#### How to use

* Check if user has a role?  `$user->hasRole('Technician')` 

* Check if user has a permission? `$user->can('verify_test') `

* Check if user has a role and permission? `$user->ability(['Doctor'], ['can_edit'])`

* Limit routes to a specific permission, there is a new `checkPerms` filter, pass it the permission, as shown below

 `array("before" => "checkPerms:manage_users") ...`


***

More information can be found at [Entrust's github page](https://github.com/Zizaco/entrust)
