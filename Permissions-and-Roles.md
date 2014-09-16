Permissions and roles prevent certain users from doing certain things. Entrust is a package that helps with this. 

#### How to use

* Check if user has a role?  `$user->hasRole('Author')` 
* Check if user has a permission? `$user->can('manage_posts') `
* Check if user has a role and permission? `$user->ability(['Author'], ['can_edit'])`

More information can be found at [Entrust's github page](https://github.com/Zizaco/entrust)
