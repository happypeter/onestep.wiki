### 用户 user

```
hpcasts.com/member/happypeter
```
user 对 blog 和 course 都是多对多比较好。
而且 老师和学员 都是member，体现大家共同建设本站的，各自平等。
如有必要未来可以给，特定会员打标签，类似于 `github staff`
其实我们也可以将用户主页改为 `hpcasts.com/happypeter`, 因为所有的课程都是 `hpcasts.com/1111-course-name` 是可以区分开的，但是为了彰显 __本站的基本元素是课程__ 所以 URL 的顶级只为课程保留。


### 博客 blog
Same as “github blog", that is

```
hpcasts.com/blog
# see all blogs
hpcasts.com/blog/12-site-news
```

### 课程（course）
@daqing believe `hpcasts.com/course/0132-course-name` is prettier

课程是 hpcasts.com 的基本元素，所以 URL 直接部署在顶级，

```
hpcasts.com/1453-javascript-basics
```
If I type `hpcasts.com/1453` I will get the course, and I shall be redirected to `hpcasts.com/1453-javascript-basics`

### 分类 cat
每门课程只能属于一个分类，分类作为一个 resource, has_many courses. 
`hpcasts.com/cat/1-web-dev` 列出具体一个分类的所有课程
`hpcasts.com/cat` 查看所有分类

### 标签 tag
标签用 taggings, 实现多对多。
一门课程可以打多个标签，这个暂时不用实现。`hpcast.com/tag/01-git`
这个肯定是很有用的，但是必要的吗？ Do Less！

### 初级/中级/高级
这个在每一门课的 record 的里，加个字段就好了，"Beginner“ "intermediate" ”advanced", 然后在 i18n 文件中给出中文翻译就行。