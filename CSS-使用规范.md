
不要把所有的 css 都放到一个 style 文件夹中，而要

```console
ls MyComponent/
MyComponent.js my-component.css
```

这样来存放。


- 整个项目不要任何的全局 css ！
- 每个 css 文件都是针对一个组件的。
- 全项目的 className 绝对不重复
- 允许使用 [styled-components](https://www.styled-components.com/)
- 总之，干掉“层叠样式表”中的“层叠”二字