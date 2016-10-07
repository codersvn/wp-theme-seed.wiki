#### view($view, $data)
> @return string

Trả về chuỗi html từ view 
$view là tên file trong /resources/views 
```
// view file: /resources/views/folder/file.blade.php
echo view('folder.file', ['key' => 'value'])
```
[https://laravel.com/docs/5.3/blade](https://laravel.com/docs/5.3/blade)
