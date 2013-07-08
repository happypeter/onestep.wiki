我们的CSS主要参考 [github 的CSS样式指导](https://github.com/styleguide/css)

>Programming is the process to design your own DSL. --Dave Tomas

## 颜色
参照 [[brand style guide]]

## 变量(variables)

全局的变量定义在这里：[onestep/app/assets/stylesheets/globals/variables.css.scss](https://github.com/happypeter/onestep/blob/master/app/assets/stylesheets/globals/variables.css.scss)

```
// Global variables that you can use anywhere.

//describable variables
$light-gray: #ececec;
$dark-gray: #666; //rgb(102, 102, 102);
$light-blue: #7ac9de;
$custom-green: #008C7E; /* http://www.sunshine-library.org/q-a/ */
$custom-green-a: #529f86;

//functional variables
$font-gray: $dark-gray;
$link-green: $custom-green;
$background-green: $custom-green-a;
```

html tag 命名可参看 http://schema.org/
#### 如何使用
在css文件的开头导入： @import "globals/variables"; 参照[这里](https://github.com/happypeter/onestep/blob/master/app/assets/stylesheets/sections/course.css.scss#L1)。

#### 如何更好的定义变量
变量的定义分为两种： **描述** 性的和 **功能** 性的，一般两者配合使用。

- 描述性的变量在定义时，要清楚而具体地说明变量的值的特点，如代码中的`$light-gray: #ececec;`和`$dark-gray: #666;`就是对颜色的值很清楚而具体的描述。但有时候描述可能很困难，比如我们自己定义的绿色`#008C7E`，就很难说明它是哪种的绿，所以我们就叫它自定义的绿：`$custom-green: #008C7E;`。而如果还有另外的自定义的绿的话，可以用字母做后缀的形式，即代码中的`$custom-green-a: #529f86;`，可以依次-b，-c。。。。。。
- 功能性的变量在定义时，要说明变量具体是用在什么地方，比如，如果用于字体的颜色，可以定义成font-color（两个单词中间用中横线`-`连接），然后配合描述性的变量来使用，如`$font-color: $dark-gray;`。如果还需要再定义的字体的颜色的话，参照上面描述性的变量的命名方法，也可以定义成`$font-color-a: $dark-gray;`，依次-b，-c。。。。。。

一般包含有具体的值的变量，都定义在描述性的变量中，而在功能性的变量中去引用。目的是更加易读，可维护性也更高。

## 链接
链接的颜色定义为[$link-green](https://github.com/happypeter/onestep/blob/master/app/assets/stylesheets/globals/variables.css.scss#L12)

#### 例子：

```sass
a {
  color: $link-green;
  &:hover {
    color: $link-green;
    text-decoration: underline;
  }
}
```

## 中文正文内容样式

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

## [Namespace 及组织结构](#namespace)
github 也不是每个页面都有 `<body class="#{controller}">` 页面多了这个也不太好使。
所以我们这样，遵照：https://github.com/styleguide/css

- 把所有 css 都要去引用的东西放在 `globals/` 下，这里只放 variables 和 mixins，没有具体元素的 style
- 把各个页面都可能用到的元器件（如评论框）放在 `components/` 下
- 插件相关的(如 `bootstrap.css`)放在 `plugins/` 之下
- 有些内容如 markdown 的风格，并不以单独的元器件的形式出现，因为它会和别的 style 去共同影响一个元素。
  我们把它放在 `shared/` 下，`shared/common.css` 中放一些全站默认的 style，如 `<body`, `<hr>`...
  
- 各个局部的（如 layout.css, about.css), 放 `sectioins/` 之下
  - 具体的一个页面如 about 页，会应用 `globals/` + `plugins` + `shared` 的样式
    但是如果我们像对 about 页面中的 img 做特殊的 styling, 就不能只写成 `img {} ` 或 `thumbnail img` 因为这样
    就会影响全站的风格，是绝不允许的。而要用一个 `<div class="employee-container">` 将 img 包含，然后 about.css
    中写 `.employee-container img{}`。另外要 __严格__ 保证 `employee-container` 这个东西只出现在 about 的相关页面中
    如果不是的话，那 `.employee-container img{ css }` 就应移动到 `shared/`
  - 局部 css 中也可已有 variables 和 mixin 的定义和使用。
  - 总之，sections/ 下的 css 文件, layout.css 也不例外(所以这里面不能出现 body 或 .container 的样式)，不能作用于本文件以外的 scope，同时也不允许局部的 class 名与全局文件中得重名。`.notificaton .highlight {}` 最好要写成 `.notification-highlight {}` , [prove for this](https://github.com/happypeter/onestep/issues/257#issuecomment-20582534)
- 在 application.css.scss 中使用sprocket 的 require, 这样 `.css.erb` 才能被处理。然后在所有用到 `globals/*` 的文件中做 variables 和 mixin 的 import。


## Nice to do
1. if you define `menu-container` in `shared/menu.css.scss` and use it to control a `ul` in about page
   Later you want to add some sepcial styling in `about.css.scss`, sure you can use `.about menu-container {}` , but don't do it, you may nastly affect how menu.css.scss works in the future. Try NOT to define the same class style in two different files. Instead you define a new class name, say `menu-about`, define its style in about.css.scss, in your view file have `<div class="menu-container menu-about">`.