### 用户 user

```
hpcasts.com/happypeter
```
老师和学员都是网站的成员（member），体现出大家是共同建设本站的，各自平等。
如有必要未来可以给特定成员加标签，类似于 `github staff`

### 博客 blog
Same as “github blog", that is

```
hpcasts.com/blog
# see all blogs
hpcasts.com/blog/12-site-news
```

### 课程（course）

follow github and speakerdeck.com
```
hpcasts.com/happypeter/html-basics
```

### 分类 cat
follow speakerdeck
https://speakerdeck.com/c/design

### 标签 tag
标签用 taggings, 实现多对多。
一门课程可以打多个标签，这个暂时不用实现。`hpcast.com/tag/01-git`
这个肯定是很有用的，但是必要的吗？ Do Less！

### 初级/中级/高级
这个在每一门课的 record 的里，加个字段就好了，"Beginner“ "intermediate" ”advanced", 然后在 i18n 文件中给出中文翻译就行。

__Edit:__ 由于现在的课程上传已经公开，所以像这种相对概念，可能上传者很难定夺。happypeter 目前的意见是把这个从具体课的 record 中去掉。未来我们可能会有一些学业PATH列表，在列表中标注这些概念也可以。需要和大家讨论后再定。


### 基本业务逻辑
一个 member 可以建一或多门 course，一个 course 中可以有一或多个 video。That's it! 暂时不要一些中间概念如“一节课”。

### URL simliar sites
- <http://instagram.com/holman/>
- <https://speakerdeck.com/happypeter>

### 讨论

- https://github.com/happypeter/onestep/issues/130
- https://github.com/happypeter/onestep/issues/173#issuecomment-15880707