
1) ```composer require osiset/laravel-shopify```

2) Package
```php artisan vendor:publish --tag=shopify-config```

3) Shopify App
In your app's settings on your Shopify Partner dashboard, you need to set the callback URL to be:
```
https://(your-domain).com/
```
And the redirect_uri to be:
```
https://(your-domain).com/authenticate
```

4)
https://github.com/osiset/laravel-shopify/wiki/Installation

Shopify App
In your app's settings on your Shopify Partner dashboard, you need to set the callback URL to be:

https://(your-domain).com/
And the redirect_uri to be:

https://(your-domain).com/authenticate
The callback URL will point to the home route, while the redirect_uri will point to the authentication route.

Routing
This package expects a route named home to exist. By default, the package has this route defined which shows a simple welcome page. To enable it, you will need to open routes/web.php and comment out the default Laravel route for /.

Optionally, to make your own, edit routes/web.php and modify the default route to use the auth.shop middleware with the home named, example:
```
Route::get('/', function () {
    return view('welcome');
})->middleware(['auth.shopify'])->name('home');
```
Next, modify resources/views/welcome.blade.php to extend this packages' layout for Shopify AppBridge abilities, example:
```
@extends('shopify-app::layouts.default')

@section('content')
    <!-- You are: (shop domain name) -->
    <p>You are: {{ Auth::user()->name }}</p>
@endsection

@section('scripts')
    @parent

    <script type="text/javascript">
        var AppBridge = window['app-bridge'];
        var actions = AppBridge.actions;
        var TitleBar = actions.TitleBar;
        var Button = actions.Button;
        var Redirect = actions.Redirect;
        var titleBarOptions = {
            title: 'Welcome',
        };
        var myTitleBar = TitleBar.create(app, titleBarOptions);
    </script>
@endsection
```
You're also welcome to incorporate Polaris as normal.

Middlewares
Middlewares are handled by the provider of this package for you.

Models
You will need to modify your Laravel user model. Normally located in app/User.php or app/Models/User.php.

```
<?php

namespace App;

use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Osiset\ShopifyApp\Contracts\ShopModel as IShopModel;
use Osiset\ShopifyApp\Traits\ShopModel;

class User extends Authenticatable implements IShopModel
{
    use Notifiable;
    use ShopModel;

    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'name', 'email', 'password',
    ];

    /**
     * The attributes that should be hidden for arrays.
     *
     * @var array
     */
    protected $hidden = [
        'password', 'remember_token',
    ];
}
```

Migrations
For the app to run you need to make sure that Laravel installs the migrations for the package. This will install the base tables needed for minimum functionality.
```
php artisan vendor:publish --tag=shopify-migrations && php artisan migrate
```

https://github.com/osiset/laravel-shopify/wiki/Installation

Fix: Osiset\ShopifyApp\Exceptions\MissingShopDomainException  refer: https://github.com/osiset/laravel-shopify/issues/594

```
For me this is what i did.

In web.php (routes)
```
Route::get('/login', function () {
    if (Auth::user()) {
        return redirect()->route('home');
    }
    return view('login');
})->name('login');

Route::middleware(['auth.shopify'])->group(function () {
    Route::get('/', function () {
        return view('welcome');
    })->name('home');

    // Other routes that need the shop user
});
```

In login.blade.php
```
<form method="GET" action="{{ route('home') }}">
   <input type="text" name="shop"/>
   <button type="submit">Submit</button>
</form>
In app/Exceptions/Handler.php

public function render($request, Throwable $exception)
{
    if ($exception instanceof MissingShopDomainException) {
        return Redirect::secure('login');
    }

    return parent::render($request, $exception);
}
```
And finally, don't forget the tip from @shota (not mandatory), which well help in local development using ngrokor localtunnel to always have https scheme.
In app/Providers/AppServiceProvider.php
```
public function boot()
{
    URL::forceScheme('https');
}
```