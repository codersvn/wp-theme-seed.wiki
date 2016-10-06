#### assets($path)
> @return string

[https://github.com/codersvn/wp-theme-seed/blob/master/bootstrap/app.php#L29](https://github.com/codersvn/wp-theme-seed/blob/master/bootstrap/app.php#L29)
```php
asset('/images/demo.png');
// trả về đường dẫn fike ảnh demo.png
```

#### view($view, $data)
> @return string

Trả về chuỗi html từ view 
$view là tên file trong /resources/views 
```
// view file: /resources/views/folder/file.blade.php
echo view('folder.file', ['key' => 'value'])
```
[https://laravel.com/docs/5.3/blade](https://laravel.com/docs/5.3/blade)

