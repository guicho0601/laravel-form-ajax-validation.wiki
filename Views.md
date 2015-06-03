## Views

Create a view using blade

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laravel Form Ajax Validation</title>
    <link href="css/bootstrap.min.css" rel="stylesheet">
  </head>
  <body>

    <form method="post" action="<?=url('save_form')?>" id="myform">
          <input type="hidden" name="_token" value="<?=csrf_token()?>">
    <div class="form-group">
        <label for="nombre">Name</label>
        <input type="text" name="name" id="name" class="form-control">
    </div>
    <div class="form-group">
        <label for="descripcion">Description</label>
        <textarea type="text" name="description" id="description" rows="5" class="form-control">
        </textarea>
    </div>
    <div class="form-group">
        <label for="tags">Tags</label>
        <input type="text" name="tags" id="tags" class="form-control">
    </div>
    <input type="submit" value="Save" class="btn btn-success">
</form>

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"></script>
    <script src="js/bootstrap.min.js"></script>
@include('vendor.ajax-validation.ajax_script', ['form' =>'#myform','request'=>'App/Http/Requests/TestRequest'])
  </body>
</html>
```

You need jQuery 1.11.2 or higher

The line most important is: 
__@include('vendor.ajax-validation.ajax_script'['form'=>'#myform','request'=>'App/Http/Requests/TestRequest'])__

> Where #myform is the id of your form and request is the namespace of your Request.
>__Note:__ Put the namespace of the request separate with `/`