Ngoài việc tương tác với database theo cách thông thường của wordpress thì ở đây có hỗ trợ thêm cách tương tác với database tương tự laravel, hữu dụng cho các dự án wordpress cần tạo thêm bảng trong SQL.
### Cách sử dụng
Tạo model 
```php
namespace App\Models;
use NFWP\Models\NFModel;
class TestModel extends NFModel
{
    protected $table = 'table_name';
}
```
Tương tác với TestModel [Laravel Eloquent](https://laravel.com/docs/5.3/eloquent)
```php
// lấy tất cả các record
TestModel::get();

// lấy các recode có điều kiện
TestModel::where('column', 'value')->get();
```
### Eloquent Relationships 

[Laravel Eloquent Relationships](https://laravel.com/docs/5.1/eloquent-relationships)