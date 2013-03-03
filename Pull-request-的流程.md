参考视频

- [github fork](http://happycasts.net/episodes/37)

## Right before you send your Pull Request
do a `git rebase upstream/master` plz. The reason: https://github.com/happypeter/onestep/pull/96


## 讨论审核一个 PR

如果你看到别人提到的问题，觉得有必要修改一下你的 PR，这时当然可以关闭这个 PR 回到本地重发一个 PR。但是也可以直接在原有的 branch 上继续做新的 commits 然后 push 上来，这样这个 PR 会自动更新，你最新的这个 commit 也将成为本 PR 的一部分。[参考](http://www.youtube.com/watch?list=UUd-EhXGbXSozuzsAAdPIn3A&feature=player_detailpage&v=61WbzS9XMwk#t=262s)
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