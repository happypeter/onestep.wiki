https://github.com/styleguide/javascript

```
# application.html.erb
<%= javascript_include_tag :application %>
<%= yield :template_js %>
```

application.js 中只写所有页面都用的到的，例如 jquery juery-ui, 把 require_tree 去掉
当然 assets/javascript/ 下还会有一些局部用到的 js 文件，未来都会在每个局部页面的 content_for :template_js 中引用。

如果局部的 js 代码不是很多，那就直接都写到 content_for 的 block 里，这样 js 和它要操作的 DOM 在同一个页面上，较为易读。


### Discuss

- <https://github.com/happypeter/happycasts/issues/38>