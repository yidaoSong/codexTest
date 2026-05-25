# Git 学习笔记

这份文档适合从零开始学习 Git，也可以作为日常命令速查表。建议边看边在一个测试文件夹里练习，Git 只有多敲几次才会真正顺手。

## 1. Git 是什么

Git 是一个分布式版本控制工具，用来记录项目文件的变化。

它能帮你做到：

- 保存代码的历史版本
- 查看每次修改了什么
- 回退到之前的版本
- 使用分支同时开发多个功能
- 和 GitHub、GitLab 等远程仓库协作

可以把 Git 理解成项目的“时间机器”。

## 2. Git 的三个区域

Git 里最重要的是三个区域：

| 区域 | 说明 |
| --- | --- |
| 工作区 | 你正在编辑的真实文件 |
| 暂存区 | 准备提交的修改 |
| 本地仓库 | 已经提交保存的版本历史 |

常见流程：

```bash
修改文件
git add 文件名
git commit -m "提交说明"
```

对应关系：

```text
工作区 -> git add -> 暂存区 -> git commit -> 本地仓库
```

## 3. 初次配置 Git

安装 Git 后，先配置用户名和邮箱：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

查看配置：

```bash
git config --list
```

只查看用户名或邮箱：

```bash
git config --global user.name
git config --global user.email
```

## 4. 创建 Git 仓库

进入项目目录：

```bash
cd 项目目录
```

初始化仓库：

```bash
git init
```

初始化后，项目里会出现一个隐藏目录 `.git`，它保存了 Git 的版本信息。

查看当前状态：

```bash
git status
```

简洁查看状态：

```bash
git status --short
```

## 5. 提交代码

查看哪些文件发生变化：

```bash
git status
```

添加某个文件到暂存区：

```bash
git add index.html
```

添加所有修改：

```bash
git add .
```

提交：

```bash
git commit -m "添加首页"
```

查看提交历史：

```bash
git log
```

简洁历史：

```bash
git log --oneline
```

带分支图：

```bash
git log --oneline --graph --decorate --all
```

## 6. 查看修改内容

查看工作区中还没有暂存的修改：

```bash
git diff
```

查看已经暂存、准备提交的修改：

```bash
git diff --staged
```

查看某一次提交的具体内容：

```bash
git show 提交ID
```

例如：

```bash
git show 57e7ba9
```

## 7. 撤销修改

撤销某个文件在工作区的修改：

```bash
git restore 文件名
```

把已经 `git add` 的文件移出暂存区，但保留文件修改：

```bash
git restore --staged 文件名
```

修改最近一次提交说明：

```bash
git commit --amend -m "新的提交说明"
```

注意：如果提交已经推送到远程仓库，修改历史要更谨慎。

## 8. 分支基础

分支可以让你在不影响主线代码的情况下开发新功能。

查看分支：

```bash
git branch
```

创建分支：

```bash
git branch feature-login
```

切换分支：

```bash
git switch feature-login
```

创建并切换分支：

```bash
git switch -c feature-login
```

合并分支：

```bash
git switch master
git merge feature-login
```

删除已经合并的分支：

```bash
git branch -d feature-login
```

强制删除分支：

```bash
git branch -D feature-login
```

## 9. 远程仓库和 GitHub

查看远程仓库：

```bash
git remote -v
```

添加远程仓库：

```bash
git remote add origin git@github.com:用户名/仓库名.git
```

第一次推送：

```bash
git push -u origin master
```

之后推送：

```bash
git push
```

从远程拉取最新代码：

```bash
git pull
```

克隆远程仓库：

```bash
git clone git@github.com:用户名/仓库名.git
```

如果远程默认分支是 `main`，命令可以写成：

```bash
git push -u origin main
```

## 10. HTTPS 和 SSH 的区别

GitHub 常见远程地址有两种。

HTTPS：

```text
https://github.com/用户名/仓库名.git
```

SSH：

```text
git@github.com:用户名/仓库名.git
```

推荐使用 SSH。配置好 SSH key 后，日常推送更方便。

测试 SSH 是否可用：

```bash
ssh -T git@github.com
```

如果看到类似下面的内容，说明认证成功：

```text
Hi 用户名! You've successfully authenticated, but GitHub does not provide shell access.
```

## 11. 解决冲突

冲突通常发生在合并分支或拉取远程代码时。

冲突文件里会出现类似内容：

```text
<<<<<<< HEAD
当前分支的内容
=======
另一个分支的内容
>>>>>>> feature-branch
```

解决步骤：

1. 打开冲突文件
2. 保留正确内容，删除冲突标记
3. 保存文件
4. 执行 `git add 文件名`
5. 执行 `git commit`

查看冲突状态：

```bash
git status
```

## 12. .gitignore 文件

`.gitignore` 用来告诉 Git 哪些文件不需要提交。

常见内容：

```gitignore
# 系统文件
.DS_Store
Thumbs.db

# 依赖目录
node_modules/
vendor/

# 构建产物
dist/
build/

# 日志文件
*.log

# 环境变量
.env
.env.*
!.env.example
```

注意：已经被 Git 跟踪的文件，即使后来写进 `.gitignore`，也不会自动停止跟踪。

如果想停止跟踪某个文件但保留本地文件：

```bash
git rm --cached 文件名
```

## 13. 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `git init` | 初始化仓库 |
| `git status` | 查看状态 |
| `git add .` | 添加所有修改到暂存区 |
| `git commit -m "说明"` | 提交代码 |
| `git log --oneline` | 查看简洁提交历史 |
| `git diff` | 查看未暂存修改 |
| `git diff --staged` | 查看已暂存修改 |
| `git branch` | 查看分支 |
| `git switch 分支名` | 切换分支 |
| `git switch -c 分支名` | 创建并切换分支 |
| `git merge 分支名` | 合并分支 |
| `git remote -v` | 查看远程仓库 |
| `git push` | 推送到远程 |
| `git pull` | 拉取远程更新 |
| `git clone 地址` | 克隆仓库 |

## 14. 推荐提交信息写法

提交信息要简短、具体，说明这次提交做了什么。

好的例子：

```text
Add pet grooming landing page
Update booking form styles
Fix mobile layout overflow
Add Git learning guide
```

也可以使用中文：

```text
添加宠物洗护店单页
修复移动端按钮换行问题
新增 Git 学习文档
```

不推荐：

```text
修改
更新
fix
代码
```

## 15. 常见工作流程

个人项目流程：

```bash
git status
git add .
git commit -m "本次修改说明"
git push
```

多人协作流程：

```bash
git pull
git switch -c feature-new-page
修改代码
git add .
git commit -m "Add new page"
git push -u origin feature-new-page
```

然后在 GitHub 上创建 Pull Request，让别人 review 后再合并。

## 16. 新手练习路线

建议按下面顺序练习：

1. 创建一个空文件夹并执行 `git init`
2. 新建 `README.md`
3. 执行 `git add README.md`
4. 执行 `git commit -m "Add README"`
5. 修改 `README.md`
6. 用 `git diff` 查看修改
7. 再提交一次
8. 创建一个新分支
9. 在新分支修改文件并提交
10. 切回主分支并合并
11. 创建 GitHub 仓库
12. 添加远程地址并推送

## 17. 遇到问题时先看什么

优先执行：

```bash
git status
```

它通常会告诉你当前处于什么状态、哪些文件有变化、下一步可以执行什么命令。

再看远程配置：

```bash
git remote -v
```

再看提交历史：

```bash
git log --oneline --decorate -5
```

很多 Git 问题都可以通过这三个命令定位。

## 18. 给自己的 Git 使用原则

- 每次提交只做一类事情
- 提交信息写清楚
- 推送前先看 `git status`
- 不确定时先不要执行强制命令
- 遇到冲突先读文件内容，再决定保留哪部分
- `.env`、密码、Token 不要提交到仓库
- 分支名尽量表达目的，例如 `feature-homepage`、`fix-mobile-layout`

## 19. 当前项目可以这样提交

如果你在当前宠物洗护店项目里继续修改页面，可以按这个流程提交：

```bash
git status
git add pet-grooming.html
git commit -m "Update pet grooming page"
git push
```

如果新增了这份文档：

```bash
git add git-learning-guide.md
git commit -m "Add Git learning guide"
git push
```

## 20. 总结

Git 的核心其实就几件事：

- `git status` 看状态
- `git add` 准备提交
- `git commit` 保存版本
- `git branch` 管理分支
- `git push` 上传远程
- `git pull` 拉取远程

先掌握这些，再逐步学习 rebase、stash、tag、cherry-pick 等高级命令，会更稳。
