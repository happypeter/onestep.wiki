### 指导思想

组件化时代，复用的应该是组件（ html+css )，而不应该是 CSS 。

>层叠样式表，只有两个致命问题，一个是层叠，一个是样式表

所有我们的目标是：干掉“层叠”二字。

另，每一行 css 都要跟它所服务的 html 紧贴。


### 对 body 的重置

直接写到 index.html 中的 style 标签内。

### 对 styled-components 的使用

目前不强求，以后应该会越用越多，styled-components 自身也还有很多东西要调整：[[styled-components 技巧总结]]


### 全局样式

尽量不要写全局样式，像

```
  a {
    text-decoration: none;
  }

  * {
    box-sizing: border-box;
  }

  p {
    margin: 0;
  }
```

这样的语句，都写到各自需要的组件中，重复几次，没啥大不了。[styled-components 官方有 injectglobal](https://www.styled-components.com/docs/api#injectglobal) 方法，但是也是不推荐过度使用。

### 具体做法

不要把所有的 css 都放到一个 style 文件夹中，而要

```console
ls MyComponent/
MyComponent.js my-component.css
```

这样来存放。


- 整个项目不要任何的全局 css 文件，每个 css 文件都是服务且只服务一个组件的
- 全项目的 className 绝对不重复
- 允许使用 [styled-components](https://www.styled-components.com/)
- 设置全局常量文件 src/constants/GlobalStyle.js 文件，存放色盘和字体等需要全局使用的信息。用 react inline style 或者 styled-components 方式使用这些常量（我们的项目不需要“可更改主题色“，同时有高保真的 sketch 图，所以重复就重复吧，尽量不必抽出成全局的变量）。
