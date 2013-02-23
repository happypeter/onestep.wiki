参考视频

- [github fork](http://happycasts.net/episodes/37)


## 一次 PR 被 merge 之后的工作流
分支名应该是跟 patch 对应的，比如上次修改了用户如果登陆就隐藏登陆框的问题，那分支名就可以叫 `hide_from` 或者叫 `hide` 都行，叫 `asmcos_work` 是没有意义的。

上次 asmcos_work 分支被 merge 之后，后续的操作应该是这样的：

1. 首先删除你自己本地的 asmcos_work 分支

        git br -D asmcos_work

1. 再删除自己 repo 的远端分支

        git push origin :asmcos_work

1. 前两部其实都是 optional 的，但是要注意的是，在写作下一个 patch 的时候要另起一个新分支

1. 首先回到自己的 master
     
        git checkout master
        git remote add upstream git@github.com:happypeter/onestep.git
        git pull upstream master #已得到最新的更新
        git checkout -b member #member 这个分支名是任意的，但是要多少带些区分性的。
        # edit edit edit... commit，如果这里耗时较长的话，还要经常对 upstream master，做一下 rebase
        git push origin member
   
1. 这样回到 github.com 对比你自己 fork 上的这个 member 分支和 upstream 的 master 分支，发出新的 Pull Request



### 一次 Pull Request 的内容越少越好
实例：https://github.com/happypeter/onestep/pull/86

内容多， maintainer 在 review 代码的时候就会很吃力。不过大家也注意到其实我的这一个 PR 是分多个 commit 的，每个 commit 都有单独的说明，所以这一点是好的。

一次 PR 会被在任意时刻 merge 到 upstream/master 之中，我们的原则是任何一个 PR 都不能把网站搞垮。也就是

upstream/master will always be production ready

以我的这个 PR 为例，如果我单独拿出前一个或者两个 commit 做 PR，那这个 PR merge 到 master 之上，我们的很多页面就是一团遭，所以是不能允许的。