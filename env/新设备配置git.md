# 新设备配置 Git 和 GitHub SSH

Windows 用 PowerShell，macOS 和 Linux 用 Bash 或 Zsh。按系统安装工具后，三者共用同一套配置流程。

## 1. 安装 Git 和 SSH 客户端

**Windows**

```powershell
winget install --id Git.Git -e --source winget
```

安装后重新打开 PowerShell。如果找不到 `ssh` 或 `ssh-keygen`，可以打开 Git Bash，后续按 macOS / Linux 的命令操作。也可以在 Windows 可选功能里安装 OpenSSH 客户端。

**macOS**

```bash
# 如果还没有 Git，安装 Xcode 命令行工具
xcode-select --install
```

**Linux**（按发行版选一条）

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install git openssh-client

# Fedora
sudo dnf install git openssh-clients
```

检查安装结果：

```sh
git --version
ssh -V
```

## 2. 配置提交身份

把示例值换成自己的。名字会显示在提交记录里，可以和 GitHub 用户名不同。邮箱用 [GitHub 已验证的邮箱或 noreply 地址](https://github.com/settings/emails)，方便 GitHub 关联提交。

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

这两项只影响提交署名。通过 SSH 访问 GitHub 还需要配置密钥。

Windows 上如果希望检出时使用 CRLF、提交时转换为 LF，可以执行 `git config --global core.autocrlf true`。已有项目先看仓库的 `.gitattributes` 和团队约定。

## 3. 检查或生成 SSH 密钥

先查看已有文件。新设备上目录不存在很正常。

```powershell
# Windows PowerShell
Get-ChildItem -Force "$HOME\.ssh"
```

```bash
# macOS / Linux / Git Bash
ls -la ~/.ssh
```

如果已有可用的 `id_ed25519` 和 `id_ed25519.pub`，直接到第 4 步。需要新密钥时执行：

```sh
ssh-keygen -t ed25519 -C "you@example.com"
```

- `-C` 是备注，也可以填设备名。
- 保存路径按回车使用默认值。如果提示覆盖已有密钥，选 `n`，先确认原密钥用途。
- 建议设置密钥口令。每台设备单独生成一对密钥，换机时便于单独撤销。
- **只复制公钥 `id_ed25519.pub`。私钥 `id_ed25519` 留在本机，不能上传或分享。**

## 4. 把公钥添加到 GitHub

```powershell
# Windows PowerShell，复制到剪贴板
Get-Content "$HOME\.ssh\id_ed25519.pub" | Set-Clipboard
```

```bash
# macOS / Linux / Git Bash，复制输出的完整一行
cat ~/.ssh/id_ed25519.pub

# macOS 也可以直接复制到剪贴板
pbcopy < ~/.ssh/id_ed25519.pub
```

打开 [GitHub → Settings → SSH and GPG keys → New SSH key](https://github.com/settings/ssh/new)。Title 填设备名，Key type 选 **Authentication Key**，在 Key 栏粘贴公钥，点击 **Add SSH key**。

## 5. 验证连接和仓库访问

```sh
ssh -T git@github.com
```

这里固定用 `git`。首次连接时，对照 [GitHub 官方 SSH 主机指纹](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)，确认一致后再输入 `yes`。

看到下面的提示，且用户名是自己的，就说明认证成功。GitHub 不提供交互式 Shell，这条测试命令返回退出码 1 也正常。

```text
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

以本笔记仓库为例，先查远程分支，再克隆：

```sh
git ls-remote git@github.com:witmoy/note.git HEAD
git clone git@github.com:witmoy/note.git
```

已有本地仓库时，在仓库目录执行 `git remote -v` 和 `git fetch origin` 即可。如果地址以 `https://` 开头，想改用 SSH，就从该仓库的 **Code → SSH** 复制地址，用 `git remote set-url origin <SSH地址>` 替换原地址。

## 可选：用 ssh-agent 缓存密钥口令

使用默认文件名时，SSH 会自动尝试读取私钥。只有想减少重复输入口令时，才需要考虑下面的配置。

**Windows（使用系统自带的 OpenSSH）**

在管理员 PowerShell 中启用服务：

```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

回到普通 PowerShell：

```powershell
ssh-add "$HOME\.ssh\id_ed25519"
ssh-add -l
```

**macOS / Linux**

```bash
# 如果当前会话没有可用的 agent，先启动一个
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

如果桌面环境已有可用的 agent，跳过第一条命令。macOS 使用系统自带的 ssh-add 时，也可以用 `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` 将口令存入钥匙串。

## 常见问题

- **Permission denied (publickey)**：运行 `ssh -vT git@github.com`，检查 `Offering public key` 对应的密钥。用 `ssh-keygen -lf "$HOME/.ssh/id_ed25519.pub"` 查看指纹，与 GitHub 账号里的密钥核对。
- **Windows 上 ssh -T 成功，Git 却失败**：用 `where.exe ssh` 查看有哪些客户端，用 `git config --show-origin --get core.sshCommand` 检查覆盖配置。Git for Windows 自带的 SSH 可能用不到 Windows 的代理服务。如果已确认使用系统 OpenSSH 和上述服务，可执行 `git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"`。这会影响当前用户的所有仓库。
- **认证成功但仓库访问失败**：检查认证提示中的账号、仓库地址，以及该账号是否有仓库权限。

参考：[GitHub 生成 SSH 密钥](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) · [测试 SSH 连接](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)
