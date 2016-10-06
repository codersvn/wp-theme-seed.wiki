### Tất cả các file scripts và stylesheet được để trong thư mục /dist
### Glulp Tasks
#### Biên dịch CSS

> file /assets/css/scss/app.scss sẽ được tự động biên dịch bằng gulp-sass ra file app.css ở thư mục /dist

```js
var gulp = require('gulp');
var sass = require('gulp-sass');
var sassGlob = require('gulp-sass-glob');
module.exports = function() {
    return gulp.src('./assets/css/scss/app.scss')
        .pipe(sassGlob())
        .pipe(sass().on('error', sass.logError))
        .pipe(gulp.dest('./dist'));
}
```
 **Command**
```
gulp sass
```