### blog
Same as “github blog", that is

```
hpcasts.com/blog
# see all blogs
hpcasts.com/12-site-news
```

### 课程（course）
课程是 hpcasts.com 的基本元素，所以 URL 直接部署在顶级，

```
hpcasts.com/1453-javascript-basics
```

### 分类
没门课程只能属于一个分类，分类作为一个 resource, has_many courses. 
`hpcasts.com/cat/1-web-dev` 列出具体一个分类的所有课程
`hpcasts.com/cat` 查看所有分类

### 标签
标签用 taggings, 实现多对多。
一门课程可以打多个标签，这个暂时不用实现。`hpcast.com/tag/01-git`
这个肯定是很有用的，但是必要的吗？ Do Less！

### 初级/中级/高级
这个在每一门课的 record 的里，加个字段就好了，"Beginner“ "intermediate" ”advanced", 然后在 i18n 文件中给出中文翻译就行。
