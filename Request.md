## Requests

You have to create a request from the console using the artisan of Laravel

```console
$ php artisan make:Request TestRequest
```

This requests usually are in app/Http/Requests

Add the rules

```php
<?php namespace App\Http\Requests;

use App\Http\Requests\Request;

class TestRequest extends Request {

	/**
	 * Determine if the user is authorized to make this request.
	 *
	 * @return bool
	 */
	public function authorize()
	{
		return true;
	}

	/**
	 * Get the validation rules that apply to the request.
	 *
	 * @return array
	 */
	public function rules()
	{
        return [
            'name'=>'required|max:5',
            'description'=>'required',
            'tags'=>'required|min:3',
        ];
	}

}
```

You can customize this rules and authorize who can have access to this request. For know more about the Laravel validations go to [Laravel Validations](http://laravel.com/docs/5.0/validation).