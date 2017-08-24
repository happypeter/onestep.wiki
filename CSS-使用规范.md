### 指导思想

组件化时代，复用的应该是组件（ html+css )，而不应该是 CSS 。

>层叠样式表，只有两个致命问题，一个是层叠，一个是样式表

所有我们的目标是：干掉“层叠”二字。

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
- 设置全局常量文件 src/constants/GlobalStyle.js 文件，存放色盘和字体等需要全局使用的信息。用 react inline style 或者 styled-components 方式使用这些常量。
