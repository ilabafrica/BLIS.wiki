Localization is localization. :point_left:

Basically all words should be in the `app/lang` folder. This enables easier translations to other languages aka localization. 

All words in the Views should be placed in `messages.php`, custom validation messages in `validation.php`

#### How to use

1. The locale can be changed programatically or in the file `/app/config/app.php` from the default (en) to any other available in the `/app/lang` folder.

1. Open the messages.php and places your word `'login' => 'Login',` 

   - In the view do `{{trans('messages.login')}}` which will output `Login`

1. Pluralization? In `messages.php` add `'user' => 'User|Users'`

   - In the view do  `{{ Lang::choice('messages.permission', 2) }}` the second parameter is if you want plural or single, 2 means the plural

More info in the [laravel docs here](http://laravel.com/docs/localization)



