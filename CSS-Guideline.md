### css coding style

https://github.com/styleguide/css

### color theme
基本色：绿色

    $link-green: #008C7E 
    color: rgba($link-green, .25);

### 链接

用色参照 http://www.sunshine-library.org/q-a/
样式参照 github

```
a {
  color: $link-green;
  &:hover {
    color: $link-green;
    text-decoration: underline;
  }
}
```

### 中文正文内容样式

```
@mixin chinese-style {
  font-family: 'Microsoft YaHei', 微软雅黑, 'SimSun', Arial, Lucida Grande, Tahoma, sans-serif;
  text-align: left;
  font-size: 14px;
  font-weight: normal;
  line-height: 22px;
  color: rgb(102, 102, 102);
  letter-spacing: 2px;
}
```