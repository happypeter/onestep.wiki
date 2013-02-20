参考视频

- [github fork](http://happycasts.net/episodes/37)


# 一次 PR 被 merge 之后的工作流
分支名应该是跟 patch 对应的，比如上次修改了用户如果登陆就隐藏登陆框的问题，那分支名就可以叫 `hide_form` 或者叫 `hide` 都行，叫 `asmcos_work` 是没有意义的。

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

# 每一个 PR 的代码都要能直接部署到产品之上

刚刚把 @asmcos 的代码 pull 了下来，本地测试报错

    Showing /home/peter/apps/onestep/app/views/comments/_comment.html.erb where line #6 raised:
    undefined method `user_path' for #<#<Class:0xb37f694>:0xb37db8c>

问题不是本 PR 中的代码有问题。而是本 PR 相关的一些地方还没有来的及改过来，哈哈。
咱们并不要求每一次代码改完，相关的东西也都改的很完美。
但是一个硬性的要求是，一个 PR 被 merge 进来之后，不能把项目搞崩。也就是 github 公司所坚持的一个大原则：

>upstream/master should always be deployable