# 学习 GitHub

这个目录用于练习 Git 和 GitHub 的基础工作流。

## 当前目标

- 初始化本地 Git 仓库
- 创建第一个文件
- 学习 `git status`、`git add`、`git commit`
- 连接 GitHub 远程仓库
- 学习分支和 Pull Request

## 第一步：初始化本地仓库

```bash
cd /Users/kimi-mac/GoogleCloud/aegis_frame/apps/学习Git
git init -b main
```

说明：

- `git init` 创建本地 Git 仓库
- `-b main` 指定初始分支名为 `main`
- `.git/` 是 Git 的本地数据库目录，macOS Finder 默认会隐藏它

## 第二步：创建第一个文件并提交

查看状态：

```bash
git status
```

把文件加入暂存区：

```bash
git add README.md
```

提交到本地仓库：

```bash
git commit -m "Initial commit"
```

说明：

- 工作区：正在编辑的文件
- 暂存区：`git add` 后准备进入下一次提交的内容
- 本地仓库：`git commit` 后保存的历史记录

## 第三步：连接 GitHub 远程仓库

添加远程仓库：

```bash
git remote add origin https://github.com/kimichen7764/learning-github.git
```

查看远程仓库：

```bash
git remote -v
```

第一次推送：

```bash
git push -u origin main
```

说明：

- `origin` 是远程仓库的本地简称
- `main` 是本地主分支
- `-u` 会建立本地 `main` 和远程 `origin/main` 的默认追踪关系
- GitHub token 只用于认证，不要写进 README 或任何仓库文件

## 日常工作流

1. 修改文件
2. 使用 `git status` 查看变化
3. 使用 `git add` 暂存变化
4. 使用 `git commit` 保存到本地历史
5. 使用 `git push` 同步到 GitHub

对应命令：

```bash
git status
git add README.md
git commit -m "Add daily Git workflow notes"
git push
```

## 分支练习

分支用于把一组改动和主线隔离开。常见做法是在新分支上开发，确认无误后再合并回 `main`。

创建并切换到新分支：

```bash
git switch -c feature/git-branch-practice
```

提交分支上的改动：

```bash
git status
git add README.md
git commit -m "Add branch practice notes"
```

把分支推送到 GitHub：

```bash
git push -u origin feature/git-branch-practice
```

## 第六步：Pull Request

在 GitHub 上创建 Pull Request：

```text
https://github.com/kimichen7764/learning-github/pull/new/feature/git-branch-practice
```

在本地查看这个 PR 大概会改哪些文件：

```bash
git diff --stat main...feature/git-branch-practice
```

在本地查看具体代码差异：

```bash
git diff main...feature/git-branch-practice
```

Pull Request 页面重点看：

- base 分支是不是 `main`
- compare 分支是不是 `feature/git-branch-practice`
- Files changed 里是否只有预期改动
- 没有 token、密码、配置文件等敏感内容

合并 Pull Request 后，本地同步 `main`：

```bash
git switch main
git pull
```

如果 GitHub 上已经合并并删除远程分支，本地也可以删除练习分支：

```bash
git branch -d feature/git-branch-practice
```

## 第七步：安装 GitHub CLI

检查是否已经安装 `gh`：

```bash
command -v gh
```

使用 Homebrew 安装 GitHub CLI：

```bash
brew install gh
```

查看版本：

```bash
gh --version
```

检查登录状态：

```bash
gh auth status
```

如果还没有登录，可以运行：

```bash
gh auth login
```

登录后，可以用 GitHub CLI 创建 Pull Request：

```bash
gh pr create --base main --head feature/git-branch-practice
```

查看当前仓库的 Pull Request：

```bash
gh pr list
```

查看当前分支对应的 Pull Request：

```bash
gh pr view
```

## 后续要学习的命令

查看提交历史：

```bash
git log --oneline --decorate --graph --all
```

查看文件差异：

```bash
git diff
git diff --staged
```

查看所有分支：

```bash
git branch
git branch -a
```

切换分支：

```bash
git switch main
git switch feature/git-branch-practice
```

合并分支：

```bash
git switch main
git merge feature/git-branch-practice
```

删除已经合并的本地分支：

```bash
git branch -d feature/git-branch-practice
```
