### Tất cả các file scripts và stylesheet được để trong thư mục /dist
### Glulp Tasks

> Chạy các task trong cửa sổ command line tại thư mục theme 

#### Để thực hiện tất cả các task
```
gulp build
```
#### Để watch sự thay đổi của các file
```
gulp watch
```

#### Biên dịch CSS

> file /assets/css/scss/app.scss sẽ được biên dịch bằng gulp-sass ra file app.css ở thư mục /dist

```
gulp sass
```
#### Biên dịch CSS

> file /assets/js/browserify sẽ được biên dịch bằng gulp-browserify ra file /dist/app.js

```
gulp browserify
```

> tất cả các file trong thư mục /assets/js/scripts sẽ được gộp lại ra file /dist/scripts.js

```
gulp scripts
```