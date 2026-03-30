# 用于清理百度网盘的 Claude Code 配置

最节省 Token 的配置，禁用所有默认工具，只开启百度网盘的 MCP 工具

## 快速开始

### 1. 获取百度网盘 Access Token

[点击获取 Access Token](https://openapi.baidu.com/oauth/2.0/authorize?response_type=token&client_id=QHOuRXiepJBMjtk0esLhrPoNlQyYd0mF&redirect_uri=oob&scope=basic,netdisk)

复制地址栏中的 `access_token` 值

例如:

`https://openapi.baidu.com/oauth/2.0/login_success#expires_in=2592000&access_token=xxx.xxx.xxx.xxx&session_secret=&session_key=&scope=basic+netdisk`

链接中的 `xxx.xxx.xxx.xxx` 就是 Access Token

### 2. 添加 MCP 到 Claude Code

将 `xxx.xxx.xxx.xxx` 替换为实际的 `access_token` 值

```sh
claude mcp add --transport sse --scope project baidu-netdisk https://mcp-pan.baidu.com/sse?access_token=xxx.xxx.xxx.xxx
```

### 3. 在 Claude Code 中使用

```text
我的网盘里有什么文件？
```

## 注意

除了删除需要手动确认，其他操作都不需要手动确认，请谨慎操作
