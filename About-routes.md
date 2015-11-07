如果后台中，有搜索功能，我们自己添加的控制器配置路由时，可以在app/routes.php中，配置类似的路由

```php
/*
|--------------------------------------------------------------------------
| Admin Customer Cpanel Routes
|--------------------------------------------------------------------------
*/
Route::group(array('prefix' => 'admin', 'before' => 'auth.backend'), function ()
{
    

	Route::group(array('prefix' => 'customers'), function()
    {
        Route::get('', array('as'=>'admin.customers.index','uses'=>'ACustomerController@index'));
        //我是在列表中进行搜索的，使用post提交的，所以定义了这个路由
        Route::post('', array('as'=>'admin.customers.index','uses'=>'ACustomerController@index')); 

        Route::get('create', array('as'=>'admin.customers.create','uses'=>'ACustomerController@create'));
        Route::get('show/{id}', array('as'=>'admin.customers.show','uses'=>'ACustomerController@show'));
        Route::post('store', array('as'=>'admin.customers.store','uses'=>'ACustomerController@store'));
        Route::get('edit/{id}', array('as'=>'admin.customers.edit','uses'=>'ACustomerController@edit'));
        Route::put('update', array('as'=>'admin.customers.update','uses'=>'ACustomerController@update'));
        Route::delete('{$customers}', array('as'=>'admin.customers.destroy','uses'=>'ACustomerController@destroy'));
    });


    //Route::resource('customers', 'ACustomerController'); //参考作者的路由进行定义，由于在customers列表页中提交`post`请，会执行到`store`方法，所以我自己使用比较笨的方法进行手动定义路由
});

```