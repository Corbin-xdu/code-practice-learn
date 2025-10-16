# Git 使用完整教程 📚

> 本教程涵盖 Git 常用操作，包括配置、密钥管理、远程仓库、分支管理、版本控制等核心功能

## 目录
- [1. 初始配置](#1-初始配置)
- [2. SSH 密钥配置](#2-ssh-密钥配置)
- [3. 远程仓库管理](#3-远程仓库管理)
- [4. 代理设置](#4-代理设置)
- [5. 分支管理](#5-分支管理)
- [6. 代码提交](#6-代码提交)
- [7. 版本追溯与回退](#7-版本追溯与回退)
- [8. 常用技巧](#8-常用技巧)

---

## 1. 初始配置

### 1.1 设置用户名和邮箱

**首次安装 Git 后必须配置**

```bash
# 配置全局用户名
git config --global user.name "Your Name"

# 配置全局邮箱
git config --global user.email "your.email@example.com"
```

**说明**：
- `--global` 参数表示全局配置，对所有仓库生效
- 这些信息会出现在每次提交记录中
- 邮箱建议使用 GitHub 账号绑定的邮箱

### 1.2 重新设置用户名和邮箱

```bash
# 修改全局用户名
git config --global user.name "New Name"

# 修改全局邮箱
git config --global user.email "new.email@example.com"

# 查看当前配置
git config --global user.name
git config --global user.email

# 查看所有配置
git config --list
```

### 1.3 为单个仓库设置不同的用户信息

```bash
# 进入仓库目录后，去掉 --global 参数
cd your-repo
git config user.name "Project Specific Name"
git config user.email "project.email@example.com"
```

---

## 2. SSH 密钥配置

### 2.1 生成新的 SSH 密钥

```bash
# 使用邮箱生成 SSH 密钥
ssh-keygen -t ed25519 -C "your.email@example.com"

# 如果系统不支持 ed25519，使用 RSA
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
```

**执行过程**：
```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/you/.ssh/id_ed25519): 
# 直接回车使用默认路径

Enter passphrase (empty for no passphrase): 
# 输入密码（可选，建议设置）

Enter same passphrase again: 
# 再次输入密码
```

### 2.2 启动 SSH 代理并添加密钥

```bash
# 启动 ssh-agent
eval "$(ssh-agent -s)"

# 添加 SSH 私钥到 ssh-agent
ssh-add ~/.ssh/id_ed25519

# 如果设置了密码，会提示输入
```

### 2.3 复制公钥到剪贴板

**macOS**:
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

**Linux**:
```bash
cat ~/.ssh/id_ed25519.pub
# 然后手动复制输出内容
```

**Windows (Git Bash)**:
```bash
clip < ~/.ssh/id_ed25519.pub
```

### 2.4 添加公钥到 GitHub

1. 登录 GitHub
2. 点击右上角头像 → **Settings**
3. 左侧菜单选择 **SSH and GPG keys**
4. 点击 **New SSH key**
5. 粘贴公钥内容，添加描述（如 "My Laptop"）
6. 点击 **Add SSH key**

### 2.5 测试 SSH 连接

```bash
# 测试 GitHub 连接
ssh -T git@github.com

# 成功会显示
# Hi username! You've successfully authenticated...
```

---

## 3. 远程仓库管理

### 3.1 添加远程仓库 (origin)

```bash
# 添加远程仓库
git remote add origin git@github.com:username/repo-name.git

# 或使用 HTTPS
git remote add origin https://github.com/username/repo-name.git
```

**说明**：
- `origin` 是远程仓库的默认名称（可以自定义）
- SSH 方式需要配置 SSH 密钥
- HTTPS 方式每次推送需要输入用户名密码（可配置凭据存储）

### 3.2 查看远程仓库

```bash
# 查看远程仓库列表
git remote -v

# 输出示例：
# origin  git@github.com:username/repo.git (fetch)
# origin  git@github.com:username/repo.git (push)
```

### 3.3 修改远程仓库地址

```bash
# 方法1：使用 set-url
git remote set-url origin git@github.com:username/new-repo.git

# 方法2：先删除再添加
git remote remove origin
git remote add origin git@github.com:username/new-repo.git
```

### 3.4 从 HTTPS 切换到 SSH

```bash
# 查看当前远程地址
git remote -v

# 切换为 SSH 地址
git remote set-url origin git@github.com:username/repo-name.git

# 验证
git remote -v
```

---

## 4. 代理设置

### 4.1 HTTP/HTTPS 代理

```bash
# 设置 HTTP 代理
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 设置 SOCKS5 代理
git config --global http.proxy socks5://127.0.0.1:7890
git config --global https.proxy socks5://127.0.0.1:7890
```

### 4.2 只为 GitHub 设置代理

```bash
# 只对 GitHub 使用代理
git config --global http.https://github.com.proxy http://127.0.0.1:7890
```

### 4.3 SSH 代理设置

编辑 `~/.ssh/config` 文件：

```bash
# macOS/Linux
nano ~/.ssh/config

# 添加以下内容
Host github.com
    User git
    ProxyCommand nc -X 5 -x 127.0.0.1:7890 %h %p
    # macOS 使用: ProxyCommand nc -X connect -x 127.0.0.1:7890 %h %p
```

### 4.4 取消代理

```bash
# 取消 HTTP 代理
git config --global --unset http.proxy
git config --global --unset https.proxy

# 取消特定网站代理
git config --global --unset http.https://github.com.proxy
```

### 4.5 查看代理配置

```bash
# 查看当前代理设置
git config --global http.proxy
git config --global https.proxy
```

---

## 5. 分支管理

### 5.1 查看分支

```bash
# 查看本地分支
git branch

# 查看所有分支（包括远程）
git branch -a

# 查看远程分支
git branch -r
```

### 5.2 创建新分支

```bash
# 创建新分支
git branch feature-login

# 创建并切换到新分支
git checkout -b feature-login

# 或使用新命令（Git 2.23+）
git switch -c feature-login
```

### 5.3 切换分支

```bash
# 切换到已存在的分支
git checkout main

# 或使用新命令
git switch main
```

### 5.4 重命名分支

```bash
# 重命名当前分支
git branch -m new-branch-name

# 将 master 分支重命名为 main（常用）
git branch -m master main

# 重命名其他分支（不在该分支上时）
git branch -m old-name new-name
```

### 5.5 删除分支

```bash
# 删除本地分支（已合并）
git branch -d feature-login

# 强制删除本地分支（未合并）
git branch -D feature-login

# 删除远程分支
git push origin --delete feature-login
```

### 5.6 推送本地分支到远程

```bash
# 推送并关联远程分支
git push -u origin main

# 后续推送只需
git push
```

### 5.7 从远程拉取新分支

```bash
# 拉取远程所有分支信息
git fetch origin

# 创建并切换到远程分支的本地副本
git checkout -b feature-login origin/feature-login

# 或使用
git switch -c feature-login origin/feature-login
```

---

## 6. 代码提交

### 6.1 基本提交流程

```bash
# 1. 查看文件状态
git status

# 2. 添加文件到暂存区
git add filename.txt          # 添加单个文件
git add .                     # 添加所有修改的文件
git add *.js                  # 添加所有 .js 文件
git add folder/              # 添加整个文件夹

# 3. 提交到本地仓库
git commit -m "feat: add login feature"

# 4. 推送到远程仓库
git push origin main
```

### 6.2 提交信息规范

建议使用 **Conventional Commits** 规范：

```bash
# 新功能
git commit -m "feat: add user authentication"

# 修复bug
git commit -m "fix: resolve login error"

# 文档更新
git commit -m "docs: update README installation guide"

# 代码重构
git commit -m "refactor: simplify user service logic"

# 性能优化
git commit -m "perf: improve query performance"

# 测试
git commit -m "test: add unit tests for auth module"

# 构建/工具
git commit -m "build: update dependencies"

# 样式修改
git commit -m "style: format code with prettier"
```

### 6.3 修改最近一次提交

```bash
# 修改提交信息
git commit --amend -m "new commit message"

# 添加遗漏的文件到上次提交
git add forgotten-file.txt
git commit --amend --no-edit

# 修改后推送（如果已推送过，需要强制推送）
git push --force origin main
```

### 6.4 撤销工作区修改

```bash
# 撤销单个文件的修改
git checkout -- filename.txt

# 或使用新命令
git restore filename.txt

# 撤销所有修改
git checkout -- .
# 或
git restore .
```

### 6.5 撤销暂存区文件

```bash
# 将文件从暂存区移除（但保留修改）
git reset HEAD filename.txt

# 或使用新命令
git restore --staged filename.txt

# 移除所有暂存的文件
git reset HEAD .
```

---

## 7. 版本追溯与回退

### 7.1 查看提交历史

```bash
# 查看完整提交历史
git log

# 单行显示
git log --oneline

# 显示最近 5 条
git log -5

# 图形化显示分支
git log --graph --oneline --all

# 查看某个文件的历史
git log -- filename.txt

# 查看详细变更
git log -p
```

### 7.2 查看提交详情

```bash
# 查看具体某次提交
git show commit-hash

# 查看最近一次提交
git show HEAD

# 查看倒数第二次提交
git show HEAD^
# 或
git show HEAD~1
```

### 7.3 版本回退

```bash
# 回退到上一个版本（保留工作区修改）
git reset --soft HEAD^

# 回退到上一个版本（不保留暂存区，保留工作区）
git reset --mixed HEAD^
# 或简写
git reset HEAD^

# 回退到上一个版本（完全回退，丢弃所有修改）
git reset --hard HEAD^

# 回退到指定版本
git reset --hard commit-hash

# 回退到前 3 个版本
git reset --hard HEAD~3
```

**参数说明**：
- `--soft`: 只移动 HEAD，暂存区和工作区不变
- `--mixed`: 移动 HEAD，重置暂存区，工作区不变（默认）
- `--hard`: 移动 HEAD，重置暂存区和工作区（危险⚠️）

### 7.4 恢复到某个历史版本

```bash
# 查看所有操作记录（包括被删除的提交）
git reflog

# 恢复到指定提交
git reset --hard commit-hash
```

### 7.5 撤销某次提交（生成新提交）

```bash
# 撤销指定提交（不修改历史）
git revert commit-hash

# 撤销最近一次提交
git revert HEAD

# 撤销但不自动提交
git revert -n commit-hash
```

**revert vs reset**：
- `reset`：移动分支指针，修改历史（危险）
- `revert`：创建新提交来撤销，不修改历史（安全）

### 7.6 检出历史版本文件

```bash
# 恢复某个文件到指定版本
git checkout commit-hash -- filename.txt

# 查看某个历史版本的文件内容（不修改工作区）
git show commit-hash:filename.txt
```

### 7.7 比较版本差异

```bash
# 比较工作区和暂存区
git diff

# 比较暂存区和最近提交
git diff --cached

# 比较两个提交
git diff commit1 commit2

# 比较两个分支
git diff branch1 branch2

# 只显示文件名
git diff --name-only
```

---

## 8. 常用技巧

### 8.1 保存临时修改

```bash
# 保存当前工作进度
git stash

# 保存时添加描述
git stash save "work in progress"

# 查看 stash 列表
git stash list

# 恢复最近的 stash
git stash pop

# 恢复指定的 stash
git stash apply stash@{0}

# 删除 stash
git stash drop stash@{0}

# 清空所有 stash
git stash clear
```

### 8.2 标签管理

```bash
# 创建轻量标签
git tag v1.0.0

# 创建附注标签
git tag -a v1.0.0 -m "Release version 1.0.0"

# 查看标签
git tag

# 查看标签详情
git show v1.0.0

# 推送标签到远程
git push origin v1.0.0

# 推送所有标签
git push origin --tags

# 删除本地标签
git tag -d v1.0.0

# 删除远程标签
git push origin --delete v1.0.0
```

### 8.3 合并分支

```bash
# 切换到目标分支
git checkout main

# 合并指定分支到当前分支
git merge feature-login

# 如果有冲突，解决后：
git add .
git commit -m "merge: resolve conflicts"
```

### 8.4 变基（Rebase）

```bash
# 将当前分支变基到 main
git rebase main

# 交互式变基（修改历史）
git rebase -i HEAD~3

# 如果有冲突：
# 1. 解决冲突
# 2. git add .
# 3. git rebase --continue

# 放弃变基
git rebase --abort
```

### 8.5 清理未跟踪文件

```bash
# 查看会删除哪些文件（模拟）
git clean -n

# 删除未跟踪的文件
git clean -f

# 删除未跟踪的文件和目录
git clean -fd
```

---

## 9. 常见问题排查

### 9.1 忘记添加 .gitignore

```bash
# 停止跟踪已提交的文件（但保留本地文件）
git rm --cached filename
git rm -r --cached folder/

# 提交
git commit -m "chore: update .gitignore"
```

### 9.2 撤销已推送的提交

```bash
# 本地回退
git reset --hard HEAD^

# 强制推送（危险⚠️，团队开发慎用）
git push --force origin main

# 更安全的方式
git revert HEAD
git push origin main
```

### 9.3 合并冲突解决

```bash
# 查看冲突文件
git status

# 手动编辑冲突文件，查找并解决:
# <<<<<<< HEAD
# 当前分支的内容
# =======
# 要合并的分支内容
# >>>>>>> branch-name

# 解决后标记为已解决
git add .
git commit -m "merge: resolve conflicts"
```

### 9.4 大文件处理

```bash
# 查看仓库大小
git count-objects -vH

# 使用 Git LFS 管理大文件
git lfs install
git lfs track "*.psd"
git add .gitattributes
git commit -m "chore: add git lfs"
```

---

## 10. 快速参考

### 常用命令速查表

| 操作 | 命令 |
|------|------|
| 初始化仓库 | `git init` |
| 克隆仓库 | `git clone <url>` |
| 查看状态 | `git status` |
| 添加文件 | `git add <file>` |
| 提交 | `git commit -m "message"` |
| 推送 | `git push origin main` |
| 拉取 | `git pull origin main` |
| 查看日志 | `git log --oneline` |
| 创建分支 | `git branch <name>` |
| 切换分支 | `git checkout <name>` |
| 合并分支 | `git merge <name>` |
| 查看差异 | `git diff` |

---

## 📌 最佳实践建议

1. ✅ **频繁提交**：小步快跑，每个功能点提交一次
2. ✅ **清晰的提交信息**：使用规范的 commit message
3. ✅ **使用分支**：主分支保持稳定，功能在分支开发
4. ✅ **及时同步**：经常 pull 保持代码最新
5. ✅ **使用 .gitignore**：忽略不必要的文件
6. ⚠️ **谨慎使用 force push**：可能覆盖他人代码
7. ⚠️ **不提交敏感信息**：密码、密钥等
8. 💡 **学会用 rebase**：保持提交历史清晰

---

## 📚 扩展学习资源

- [Git 官方文档](https://git-scm.com/doc)
- [Pro Git 中文版](https://git-scm.com/book/zh/v2)
- [GitHub 官方指南](https://docs.github.com/cn)
- [Learn Git Branching](https://learngitbranching.js.org/?locale=zh_CN) - 可视化学习

---

**最后更新**: 2025-10-16  
**作者**: Corbin  
**许可**: MIT License