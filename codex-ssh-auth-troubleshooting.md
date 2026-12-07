# 如何给 SSH 服务器上的 Codex 换账号

ChatGPT 桌面端通过 SSH 在服务器上启动 Codex。要给远程项目换账号，应在服务器上重新登录 Codex，再回桌面端验证远程聊天。[桌面端 SSH 连接说明](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host)

## 1. 在服务器上退出旧账号

在桌面端远程项目的右侧打开终端，进入 Linux shell。如果右侧正在运行 Codex CLI，先输入 `/exit` 回到 shell。也可以在 Windows PowerShell 里执行 `ssh SSH_ALIAS`，其中 `SSH_ALIAS` 是本机配置的远程主机别名。

先用 `hostname` 确认已进入目标服务器，再退出旧账号。

```bash
hostname
codex logout
```

## 2. 用新 ChatGPT 账号登录

在本地浏览器登录有 Codex 使用权限的新账号，打开 ChatGPT 的 **设置 → 账户安全与登录**，向下找到「应用安全」，启用 Codex 的设备代码登录。组织工作区可能需要管理员启用。[设备代码登录说明](https://learn.chatgpt.com/docs/auth#preferred-device-code-authentication-beta)

回到远程 shell，运行下面的命令。用本地浏览器打开终端给出的链接，确认授权页面选中的是新账号，再输入终端显示的一次性代码。

```bash
codex login --device-auth
```

等远程终端提示登录成功，再检查登录状态。

```bash
codex login status
```

如果找不到设备代码开关，可以在 **Windows PowerShell** 里运行下面的命令，用 SSH 转发 Codex 默认的浏览器登录回调端口。

```powershell
ssh -L 1455:localhost:1455 SSH_ALIAS
```

连上后，在这个窗口的远程 shell 运行 `codex login`，保持终端打开，然后用本地浏览器打开命令打印的链接，选择新账号完成授权。[SSH 转发登录说明](https://learn.chatgpt.com/docs/auth#fallback-forward-the-localhost-callback-over-ssh)

## 3. 回桌面端重连并测试

在 **设置 → 连接 → SSH** 中重连主机，然后在**左侧远程项目**下新开聊天，发「请运行 `hostname`，只返回结果」。收到预期的远程主机名，就确认桌面聊天可以在服务器上执行命令。右侧 CLI 正常回复只能验证它自己的会话。

## 排障 Tip：换号成功后，桌面聊天仍报 401

这次右侧远程 CLI 已能回复，左侧桌面聊天仍报 `workspace routing discovery unauthorized (401)`。排查发现，重连启动了新的 SSH 代理，但它仍接到了换号前启动的 `app-server`。旧服务没有读到已登录账号。停止旧服务再重连，桌面聊天恢复。[同类问题记录](https://github.com/openai/codex/issues/47456)

遇到同样的现象，可以从 Windows PowerShell 单独开一条 SSH 连接，方便在桌面端内置终端断开时继续检查。

```powershell
ssh -o ClearAllForwardings=yes SSH_ALIAS
```

进入远程 shell 后，确认当前主机，再查看当前用户的 Codex 进程。`-ww` 让 `ps` 显示完整命令行。

```bash
hostname
ps -ww -u "$(id -un)" -o pid,user,stat,lstart,args | grep '[c]odex.*app-server'
```

`app-server --listen unix://` 是监听服务，`app-server proxy` 是桌面端的 SSH 代理。根据进程属主、启动时间和连接关系确认目标。如果有多个监听服务，先核实当前桌面连接对应的那个。

确认旧监听服务没有正在运行的 Codex 任务后，把下方的 `OLD_PID` 换成核对过的进程号。第一条复查仍匹配时，再发送 `TERM`。

```bash
ps -ww -p OLD_PID -o pid,user,stat,lstart,args
kill -TERM OLD_PID
ps -ww -p OLD_PID -o pid,stat,lstart,args
```

最后一条命令只显示表头，表示旧进程已退出。如果桌面端内置终端停在 `kill` 那一行，就从独立的 SSH 终端复查。确认退出后，回到第 3 步重新连接并测试。
