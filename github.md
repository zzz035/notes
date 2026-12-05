# Git 实用指南（Windows & GitHub）

这份指南整理了 Git 的核心概念、初次配置、日常高频命令以及常见报错排查，适合作为日常开发的速查手册。

## 一、基础概念速览

* **Repository（仓库）**：存放项目代码、文档以及所有修改历史的地方。分为**本地仓库**（你电脑上的文件夹）和**远程仓库**（GitHub 上的仓库）。
* **工作区（Working Directory）**：你平时在电脑里直接编辑文件的地方。
* **暂存区（Staging Area）**：准备提交的改动临时存放区（通过 `git add` 放入）。
* **提交（Commit）**：把暂存区的内容正式打包成一个历史版本记录（通过 `git commit` 完成）。

## 二、初次使用配置

安装好 Git 后，打开 PowerShell 或 Git Bash，只需配置一次身份信息：

```powershell
# 设置你的名字（会显示在提交记录里）
git config --global user.name "你的名字"

# 设置你的邮箱（建议与 GitHub 注册邮箱一致）
git config --global user.email "你的邮箱@example.com"

# 查看当前配置是否生效
git config --list
```

### 配置 SSH 密钥（推荐，免去反复输入密码）

1. **生成密钥**（一路按回车使用默认设置即可）：

   ```powershell
   ssh-keygen -t ed25519 -C "你的邮箱@example.com"
   ```

2. **复制公钥**（Windows PowerShell）：

   ```powershell
   Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
   ```

3. **添加到 GitHub**：登录 GitHub → 右上角头像 → **Settings** → **SSH and GPG keys** → **New SSH key** → 粘贴公钥并保存。

4. **验证连接**：

   ```powershell
   ssh -T git@github.com
   ```

   看到 `Hi 你的用户名! You've successfully authenticated` 即表示配置成功。

## 三、日常核心工作流

### 1. 从 GitHub 克隆已有仓库（最常用）

```powershell
# 使用 HTTPS 地址
git clone https://github.com/用户名/仓库名.git

# 或使用 SSH 地址（配好 SSH 后推荐）
git clone git@github.com:用户名/仓库名.git
```

### 2. 把本地已有文件夹上传到 GitHub

如果本地已经有现成的项目文件夹，按以下 5 步将其同步到 GitHub：

1. **在 GitHub 上新建一个空仓库**
   登录 GitHub → 点击右上角 **+** → **New repository** → 填好仓库名称并选好公开或私有。**注意不要勾选** `Add a README file`、`.gitignore` 或 `license`，保持仓库完全为空，然后点击 **Create repository**，复制页面显示的仓库地址（HTTPS 或 SSH）。

2. **进入本地文件夹并初始化为 Git 仓库**

   ```powershell
   cd D:\你的文件夹路径
   git init
   ```

3. **把文件夹里的内容提交到本地仓库**（Git 只能推送已经 commit 的文件）

   ```powershell
   git add .
   git commit -m "first commit"
   ```

4. **将本地分支设为 `main` 并关联 GitHub 远程仓库**

   ```powershell
   git branch -M main
   git remote add origin <你的仓库地址>
   ```

   > 可运行 `git remote -v` 验证，能看到 `origin` 对应的 `(fetch)` 和 `(push)` 地址即表示关联成功。

5. **首次推送到 GitHub**

   ```powershell
   git push -u origin main
   ```

   > 加了 `-u` 绑定默认分支后，以后每次更新只需执行 `git push` 即可。

### 3. 日常提交“三板斧”

每次修改完文件，按以下顺序保存并同步到 GitHub：

```powershell
# 1. 查看当前哪些文件被修改了（随时可以运行，非常安全）
git status

# 2. 将修改的文件添加到暂存区
git add .                  # 添加当前目录下所有改动
# git add 文件名           # 或者只添加单个指定文件

# 3. 提交到本地仓库，并写明本次修改了什么
git commit -m "简短的修改说明，例如：新增学习笔记"

# 4. 推送到 GitHub 远程仓库
git push
```

### 4. 拉取远程最新代码

如果你在网页端修改了文件，或者换了一台电脑继续工作，动手修改前先拉取最新版本：

```powershell
git pull
```

## 四、查看历史与撤销修改

### 查看提交记录

```powershell
# 查看详细提交历史（按 q 退出）
git log

# 简洁模式，一行显示一条记录
git log --oneline
```

### 常见“后悔药”

```powershell
# 1. 还没 git add：放弃工作区某个文件的修改，恢复到上次提交的状态
git restore 文件名

# 2. 已经 git add，但还没 commit：把文件从暂存区撤回（保留文件里的修改）
git restore --staged 文件名

# 3. 刚 commit 完，发现提交说明写错了（还没 push）：修改最后一次的说明
git commit --amend -m "新的提交说明"
```

## 五、分支管理基础

分支可以让你在不影响主线（通常是 `main`）的情况下开发新功能或做实验。

```powershell
# 查看所有本地分支
git branch

# 创建并切换到新分支
git switch -c 新分支名

# 切换回主分支
git switch main

# 将其他分支的改动合并到当前分支（先切回 main 再执行）
git merge 要合并的分支名

# 删除已经合并完的旧分支
git branch -d 旧分支名
```

## 六、忽略不需要上传的文件（.gitignore）

在项目根目录创建一个名为 `.gitignore` 的文件，把不想上传到 GitHub 的文件或文件夹写进去（例如密码文件、临时缓存、庞大的依赖包）：

```text
# 忽略所有 .log 结尾的日志文件
*.log

# 忽略整个文件夹
node_modules/
.vscode/

# 忽略特定文件
secret.txt
```

## 七、常见问题与报错排查

* **克隆私有仓库报 `remote: Repository not found`**
  通常是本地未登录或缓存了其他 GitHub 账号的凭据。可以尝试在地址中指定用户名：`git clone https://你的用户名@github.com/你的用户名/仓库名.git`；若仍不弹窗登录，打开 Windows **凭据管理器 → Windows 凭据**，删除 `git:https://github.com` 后重试。

* **SSH 连接报 `Permission denied (publickey)`**
  说明当前电脑还没有把 SSH 公钥添加到 GitHub 账号中。按上文“二、初次使用配置 → 配置 SSH 密钥”的步骤生成并添加公钥即可。

* **首次推送报 `rejected ... fetch first`**
  通常是因为在 GitHub 建仓库时勾选了 README，导致云端和本地历史不一致。先执行以下命令合并，再重新推送：

  ```powershell
  git pull origin main --allow-unrelated-histories
  git push -u origin main
  ```

* **关联远程报 `error: remote origin already exists`**
  说明该文件夹以前绑定过别的远程仓库地址，改用替换命令更新地址即可：

  ```powershell
  git remote set-url origin <新的仓库地址>
  ```

## `warning: LF will be replaced by CRLF the next time Git touches it`

* **含义与原因：** 这不是报错，`git add` 已经成功执行。Windows 默认换行符为 `CRLF`（`\r\n`），Linux/macOS 及多数编辑器默认使用 `LF`（`\n`）。Windows 版 Git 默认开启了自动转换（`core.autocrlf = true`），检测到 `LF` 文件后会提示下次检出或更新工作区时自动转为 `CRLF`。
* **处理方式：**
  * **仅存笔记/文档（不关心换行符）：** 直接忽略警告，继续执行 `git commit` 和 `git push` 即可。
  * **跨 Windows / Linux 同步或包含脚本文件（推荐）：** 修改全局配置，提交时统一保持 `LF`，检出到 Windows 时不再转换为 `CRLF`：
    ```powershell
    git config --global core.autocrlf input
    # 若希望完全禁用换行符自动转换，也可设为 false
    ```
    设置后重新运行 `git add .`，警告即可消除。

## 撤销 Git 仓库（取消 `git init` / 拆分为多个子仓库）

如果不小心在父目录执行了 `git init`，想把该目录恢复成普通文件夹，并改为让各个子文件夹分别作为独立的 Git 仓库，核心操作是**删除父目录下的隐藏 `.git` 文件夹**。

> **注意：** 删除 `.git` 只会清除 Git 版本历史和远程绑定，**不会删除你的实际文件**，但已有的本地 Commit 记录无法通过回收站恢复。

### 1. 取消父目录的 Git 仓库状态

在 Windows PowerShell 中进入父目录并删除 `.git`：

```powershell
cd D:\你的父文件夹路径

# 查看确认 .git 存在
ls -Force

# 强制删除 .git 文件夹（Linux/macOS 可用 rm -rf .git）
Remove-Item -Recurse -Force .git

# 验证是否已还原为普通文件夹
git status