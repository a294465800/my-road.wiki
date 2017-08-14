### I. 写在前头
> 这是[pcottle](https://github.com/pcottle)大神写的游戏：[Learn Git Branching](http://learngitbranching.js.org/)。可以快速，深刻的学习一遍Git的命令。
### II. 笔记
i. 基础篇
> 1.`git commit`    
提交修改。    
> 2. `git branch`    
新建分支，例如`git branch newBranch`，如果想要快速新建分支同时切换到当前分支：`git checkout -b newBranch`。    
> 3. `git merge`    
合并分支，例如，当前在 master 分支，这时，`git merge newBranch`，把 newBranch 合并到 master 中。    
> 4. `git rebase`    
类似合并分支，但目的是为了把分支合并到同一条 master 下，让提交历史更加清晰有条理，例如`git rebase master`把分支合并到 master 下面。利用 `git rebase -i START END`可以修改提交的 commit 顺序，然后合并到新的分叉，这里的 START 是将要得到的新分叉的起点， END 是要排序的最后一个 commit 历史，这样，就可以排 START 和 END 之间的 commit 的顺序了。