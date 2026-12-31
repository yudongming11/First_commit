# GitHub 与远程同步学习总结

> 来源：<https://xn--ygr25xpohxwz.com/zero-to-fullstack/lessons/module-3-4/>

## 一、这一节解决什么问题

本地 Git 解决的是“版本可回退”，GitHub 远程仓库解决的是：

1. **代码备份**：即使服务器损坏或更换电脑，也能从远程仓库重新获取代码。
2. **多人协作**：不同电脑可以围绕同一个远程仓库同步代码。
3. **线上部署**：部署服务器可以从同一远程仓库获取固定版本的代码。

可以这样理解：

- Git：保存本地版本历史
- GitHub：保存网络上的远程副本
- `git commit`：保存到本地仓库
- `git push`：把本地提交同步到 GitHub
- `git pull`：把 GitHub 上的更新拉回本地

> 重点：只执行 `git commit`，代码仍然只在本地；还必须执行 `git push`。

## 二、本节要掌握的完整流程

```text
在 GitHub 创建空仓库
        ↓
配置 SSH 公钥
        ↓
把本地仓库关联到 origin
        ↓
第一次 git push
        ↓
到 GitHub 页面确认文件
        ↓
以后重复 git add、git commit、git push
```

## 三、在 GitHub 创建空仓库

1. 登录 GitHub。
2. 新建仓库。
3. Public 和 Private 都可以，根据需求选择。
4. 本地已有项目时，不要勾选：

   ```text
   Initialize this repository with a README
   ```

原因是：本地已经存在文件，远程保持为空，第一次推送更简单。

创建完成后，复制仓库的 SSH 地址，形式类似：

```text
git@github.com:你的用户名/仓库名.git
```

## 四、配置 SSH

SSH 每台电脑配置一次。

### 1. 生成密钥对

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
```

连续询问时可以直接按回车，使用默认位置。

生成后会得到：

- `~/.ssh/id_ed25519`：私钥，不能泄露给任何人
- `~/.ssh/id_ed25519.pub`：公钥，可以添加到 GitHub

### 2. 查看公钥

```bash
cat ~/.ssh/id_ed25519.pub
```

复制输出中的完整一行。

### 3. 添加到 GitHub

进入：

```text
GitHub → Settings → SSH and GPG keys → New SSH key
```

粘贴完整公钥并保存。

### 4. 验证 SSH

```bash
ssh -T git@github.com
```

如果显示认证成功，就说明服务器可以使用 SSH 连接 GitHub。

如果 SSH 一时无法配置成功，可以先临时使用 HTTPS 仓库地址把同步流程跑通。

## 五、关联本地仓库和远程仓库

进入项目目录：

```bash
cd ~/new
```

添加远程仓库地址：

```bash
git remote add origin git@github.com:你的用户名/仓库名.git
```

这里的 `origin` 是远程仓库常用的别名，不是 GitHub 的固定名称。

检查配置：

```bash
git remote -v
```

正确时应能看到：

```text
origin  git@github.com:你的用户名/仓库名.git (fetch)
origin  git@github.com:你的用户名/仓库名.git (push)
```

如果 `origin` 已经存在但地址错误：

```bash
git remote set-url origin git@github.com:你的用户名/仓库名.git
```

> 注意：`git push` 不会自动创建 GitHub 仓库，也不会自动配置 `origin`。必须先创建远程仓库，再执行 `git remote add`。

## 六、第一次推送

先确认当前分支：

```bash
git branch
```

如果当前分支叫 `main`：

```bash
git push -u origin main
```

如果当前分支叫 `master`：

```bash
git push -u origin master
```

其中：

- `origin`：远程仓库别名
- `main` 或 `master`：要上传的分支名
- `-u`：建立本地分支与远程分支的跟踪关系

第一次成功推送后，以后通常只需要：

```bash
git push
```

## 七、在 GitHub 页面确认

打开 GitHub 仓库页面，确认能看到项目中的文件，例如：

- `index.html`
- `style.css`
- `script.js`
- `.gitignore`

如果文件已经出现，说明“本地保存到 GitHub 远程同步”的链路已经成功。

## 八、以后每次更新代码的标准流程

```bash
git add .
git commit -m "写清楚这次改了什么"
git push
```

三条命令分别表示：

1. `git add .`：把修改加入暂存区。
2. `git commit`：创建本地提交记录。
3. `git push`：把本地提交上传到 GitHub。

这不是自动备份，每次修改并提交后都必须主动执行 `git push`。

## 九、GitHub Desktop

如果暂时不想记太多命令，可以使用 GitHub Desktop：

- 可视化查看文件修改
- 图形化执行 Commit
- 一键执行 Push

GitHub Desktop 和命令行操作的是同一个 Git 仓库，可以随时切换。

## 十、必须记住的关键概念

### 1. origin 是远程地址的别名

`origin` 不是 GitHub，也不是命令。真正决定上传位置的是 `git remote -v` 显示的 URL。

### 2. push 是上传本地提交

`git push` 把本地已经 `commit` 的内容发送到 GitHub。

### 3. pull 是拉取远程更新

`git pull` 把 GitHub 上的新内容下载到本地。

### 4. commit 和 push 是两步

`commit` 只写入本地历史；`push` 才会同步到 GitHub。

### 5. 分支名必须一致

本地分支叫 `main`，就推送 `main`；本地分支叫 `master`，就推送 `master`。

### 6. SSH 私钥不能外传

可以复制到 GitHub 的只有 `id_ed25519.pub` 公钥。

## 十一、常见问题

### 1. `fatal: 'origin' does not appear to be a git repository`

原因：没有配置名为 `origin` 的远程地址。

检查：

```bash
git remote -v
```

配置：

```bash
git remote add origin git@github.com:你的用户名/仓库名.git
```

### 2. `error: src refspec main does not match any`

原因：本地没有 `main` 分支，或者当前名称为 `master`。

检查：

```bash
git branch
git log --oneline -3
```

如果使用 `master` 分支：

```bash
git push -u origin master
```

### 3. `Permission denied (publickey)`

原因：SSH 公钥没有正确添加到 GitHub。

检查：

```bash
ssh -T git@github.com
cat ~/.ssh/id_ed25519.pub
```

### 4. `Repository not found`

原因：仓库地址、用户名或仓库名错误，或者当前账号没有访问权限。

### 5. GitHub 连接失败

原因可能是网络连接或校园网限制，需要先确认服务器能够访问 GitHub；也可以先尝试 HTTPS 地址验证问题所在。

## 十二、本节总结

完成这一节后，应具备以下能力：

1. 在 GitHub 创建空仓库。
2. 生成并配置 SSH 公钥。
3. 使用 `git remote add origin` 关联远程地址。
4. 把本地分支第一次推送到 GitHub。
5. 使用 `git add`、`git commit`、`git push` 持续同步代码。
6. 理解本地仓库、远程仓库、`commit`、`push` 和 `pull` 的关系。

最终形成的基本模型是：

```text
本地文件 → 暂存区 → 本地 Git 提交 → GitHub 远程仓库
```

下一阶段可以基于这条同步链路继续学习代码部署。
