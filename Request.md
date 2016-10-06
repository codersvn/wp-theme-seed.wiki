#### request()
> @return \Illuminate\Http\Request

```
request()->get($key); // lấy ra giá trị của biến trong request
request()->has($key); // kiểm tra trong request có biến hay ko 
request()->is($method); // kiểm tra request có phải một method nào đó hay không (post, get, put, delete ...)
request()->all(); // lấy ra tất cả các giá trị của request
```
[https://laravel.com/docs/5.1/requests](https://laravel.com/docs/5.1/requests)