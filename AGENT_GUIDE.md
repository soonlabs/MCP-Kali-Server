# Kali 工具 Agent 接入指南

2026-12-01 · Jamie

## 概述

按下面 3 步做完，你的 agent 就能调用远程 Kali 服务器上的 12 个安全工具。工具名称和参数由 agent 自动获取，不需要手写工具定义。

```
你的 agent  --MCP (stdio)-->  client.py（运行在你的机器上）  --HTTP + API key-->  Kali API 服务器（54.65.196.65:8080，命令在这里执行）
```

你不需要改任何代码，只需要在本机准备好 `client.py`，再在 agent 里填三项配置。

## 准备工作

- Python 3.10 或以上，用 `python3 --version` 查看
- 能访问仓库 `soonlabs/MCP-Kali-Server`
- API key：私下找 Jamie 要，不要通过群聊、文档或代码仓库传递

## 第 1 步：拉代码并安装依赖

```bash
git clone git@github.com:soonlabs/MCP-Kali-Server.git
cd MCP-Kali-Server
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt "mcp<2"
pwd   # 记下这个绝对路径，第 3 步要用
```

`"mcp<2"` 不能省。mcp 2.x 删掉了 `FastMCP`，不加的话 `client.py` 一启动就报错。

然后把拿到的 key 设成环境变量，后面的命令都从这里读取：

```bash
export KALI_API_KEY=<你拿到的 key>
```

## 第 2 步：验证能连上服务器

```bash
curl -H "Authorization: Bearer $KALI_API_KEY" http://54.65.196.65:8080/health
```

返回结果里有 `"status": "healthy"` 就说明连通了。如果返回 `{"error":"Unauthorized"}`，说明 key 不对。

## 第 3 步：在 agent 里接入

不管用哪个 agent 框架，MCP 配置都是下面三项。把 `/绝对路径` 换成第 1 步 `pwd` 输出的路径：

```
command: /绝对路径/MCP-Kali-Server/.venv/bin/python
args:    ["/绝对路径/MCP-Kali-Server/client.py", "--server", "http://54.65.196.65:8080"]
env:     {"KALI_API_KEY": "<key>"}
```

接进框架之前，先用下面这段脚本确认能列出工具、也能调用。这段脚本已经实测通过。保存为 `test_kali.py`，改好 `REPO` 后运行 `.venv/bin/python test_kali.py`：

```python
import asyncio, json, os
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

REPO = "/绝对路径/MCP-Kali-Server"

params = StdioServerParameters(
    command=f"{REPO}/.venv/bin/python",
    args=[f"{REPO}/client.py", "--server", "http://54.65.196.65:8080"],
    env={"KALI_API_KEY": os.environ["KALI_API_KEY"]},
)

async def main():
    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # 列出所有工具：名称、说明、参数的 JSON Schema
            tools = await session.list_tools()
            for t in tools.tools:
                print(t.name)

            # 调用一个工具，返回的结果是 JSON 字符串
            result = await session.call_tool("server_health", {})
            print(json.loads(result.content[0].text)["status"])

asyncio.run(main())
```

能打印出 12 个工具名，最后一行是 `healthy`，就说明成功了。之后把上面那三项填进你的 agent 框架。框架启动时会自动获取工具列表交给模型。

## 可用工具一览

下表供人查阅，agent 会自动获取这些信息。带 \* 的是必填参数。

| 工具名 | 用途 | 参数 |
| --- | --- | --- |
| `execute_command` | 在服务器上执行任意 shell 命令 | `command`\* |
| `nmap_scan` | 端口和服务扫描 | `target`\*、`scan_type`（默认 `-sV`）、`ports`、`additional_args` |
| `gobuster_scan` | 目录、子域名、vhost 爆破 | `url`\*、`mode`（`dir`/`dns`/`fuzz`/`vhost`，默认 `dir`）、`wordlist`、`additional_args` |
| `dirb_scan` | Web 目录扫描 | `url`\*、`wordlist`、`additional_args` |
| `nikto_scan` | Web 服务器漏洞扫描 | `target`\*、`additional_args` |
| `sqlmap_scan` | SQL 注入检测 | `url`\*、`data`（POST 数据）、`additional_args` |
| `metasploit_run` | 运行 Metasploit 模块 | `module`\*、`options`（对象，如 `{"RHOSTS": "..."}`） |
| `hydra_attack` | 口令爆破 | `target`\*、`service`\*、`username` 和 `username_file` 二选一\*、`password` 和 `password_file` 二选一\*、`additional_args` |
| `john_crack` | 破解哈希 | `hash_file`\*、`wordlist`、`format_type`、`additional_args` |
| `wpscan_analyze` | WordPress 漏洞扫描 | `url`\*、`additional_args` |
| `enum4linux_scan` | Windows / Samba 信息枚举 | `target`\*、`additional_args`（默认 `-a`） |
| `server_health` | 查看服务器状态和工具安装情况 | 无 |

目前服务器上还没装 nmap、gobuster、dirb、nikto，这几个工具暂时调用不了，`execute_command` 可以正常用。

## 注意事项

- **超时**：服务器上每条命令最长运行 180 秒，超时会被终止，只返回已有的输出（此时结果里 `timed_out` 为 true）。agent 框架里 MCP 工具调用的超时要设到 180 秒以上，有的框架默认只有几秒。
- **安全规则要写进 system prompt**：`client.py` 里的 `SAFETY_INSTRUCTIONS` 是一段防提示词注入的规则，很多框架不会自动把它放进 prompt。把这段内容复制到你的 agent 的 system prompt 里。
- **只开放需要的工具**：`execute_command` 能在服务器上执行任意命令。如果 agent 只做扫描，就在框架的工具白名单里只放需要的工具。
- **只扫描已授权的目标**：未经授权扫描他人系统是违法的。
- **保管好 key**：只放在环境变量或密钥管理工具里，不要写进代码，也不要提交到仓库。所有人共用同一个 key，一旦泄露要马上告诉 Jamie 换新 key。

## 常见问题

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 返回 `Authentication failed: check KALI_API_KEY / --api-key`，或 HTTP 401 | key 没传，或者传错了 | 检查 `env` 里的 `KALI_API_KEY` |
| 报错 `No module named 'mcp.server.fastmcp'` | 装成了 mcp 2.x | 运行 `.venv/bin/pip install "mcp<2"` |
| 返回 `Request failed: ...`，提示连接失败或超时 | 网络不通，或者服务器没启动 | 先跑第 2 步的 curl，还是不通就找 Jamie |
| `nmap_scan` 等返回 `No such file or directory: 'nmap'` | 服务器上没装这个工具 | 找 Jamie 安装，或者先用 `execute_command` |
