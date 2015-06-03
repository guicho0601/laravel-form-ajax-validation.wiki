## Requests

Debes de crear un request desde la consola utilizando php artisan

```console
$ php artisan make:Request TestRequest
```

Los requests generalmente se encuentran en la ruta app/Http/Requests

Agrega tus reglas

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

Las reglas dependerán de las validaciones que necesites para tu form. Para saber mas sobre las validaciones de Laravel ve la documentación oficial [Laravel Validations](http://laravel.com/docs/5.0/validation).