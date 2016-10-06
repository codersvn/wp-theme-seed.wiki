#### assets($path)
> @return string

[https://github.com/codersvn/wp-theme-seed/blob/master/bootstrap/app.php#L29](https://github.com/codersvn/wp-theme-seed/blob/master/bootstrap/app.php#L29)
```php
asset('/images/demo.png');
// trả về đường dẫn fike ảnh demo.png
```
#### request()
> @return \Illuminate\Http\Request

```
request()->get($key); // lấy ra giá trị của biến trong request
request()->has($key); // kiểm tra trong request có biến hay ko 
request()->is($method); // kiểm tra request có phải một method nào đó hay không (post, get, put, delete ...)
request()->all(); // lấy ra tất cả các giá trị của request
```
[https://laravel.com/docs/5.1/requests](https://laravel.com/docs/5.1/requests)

#### view($view, $data)
> @return string

Trả về chuỗi html từ view 
$view là tên file trong /resources/views 
```
// view file: /resources/views/folder/file.blade.php
echo view('folder.file', ['key' => 'value'])
```
[https://laravel.com/docs/5.3/blade](https://laravel.com/docs/5.3/blade)

### Send mail
```
$user   = get_user_by('ID', 1);
Mail::send('emails.reminder', ['user' => $user], function ($m) use ($user)
    $m->from('hello@vicoders.com', 'Your Application');

    $m->to($user->user_email)->subject('Your Reminder!');
});
```