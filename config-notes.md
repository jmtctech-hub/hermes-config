# Hermes 多 Provider 配置记录

日期：2026-05-17

## 配置概览

### 模型 Provider（Hermes 直接使用）

| Provider | 模型 | Base URL | 代理 | 认证方式 |
|----------|------|----------|------|----------|
| deepseek | deepseek-v4-pro | api.deepseek.com/v1 | 直连 | DEEPSEEK_API_KEY |
| openai | gpt-4.1 / o3 / gpt-4o | api.openai.com/v1 | Clash 172.24.160.1:7890 | OPENAI_API_KEY |
| glm | glm-4.6 | open.bigmodel.cn/api/paas/v4 | 直连 | GLM_API_KEY |

配置位置：~/.hermes/config.yaml（providers 段）

### 子 Agent

| 工具 | 命令 | 后端模型 | 运行方式 |
|------|------|----------|----------|
| claude-glm | /home/lee/bin/claude-glm | GLM-4.6（智谱 Anthropic API） | cmd.exe 桥接（OAuth 在 Windows） |

## 使用方法

### 切换模型

```bash
# 命令行
hermes chat --provider openai -m gpt-4.1
hermes chat --provider glm -m glm-4.6
hermes chat  # 默认 deepseek

# 会话中
/model
```

### 调用 Claude Code + GLM

```bash
# 一次性任务
claude-glm -p "任务描述" --max-turns 10 --allowedTools "Read,Write,Bash"

# 交互模式
claude-glm
```

Hermes 会话中可直接让我调用 claude-glm 执行编程任务。

## 关键配置细节

### Clash 代理
- Clash Verge 运行在 Windows 上
- 端口：mixed-port 7890，allow-lan: true
- WSL2 通过 Windows 宿主 IP 访问：172.24.160.1:7890
- 环境变量：HTTP_PROXY / HTTPS_PROXY in ~/.hermes/.env

### WSL2 与 Windows 交互
- Claude Code OAuth session 存储在 Windows 侧
- WSL 调用需通过 `cmd.exe /c` 桥接
- workdir 需使用 /mnt/c/... 路径

### API Keys 位置
- ~/.hermes/.env：OPENAI_API_KEY, GLM_API_KEY, DEEPSEEK_API_KEY, HTTP_PROXY, HTTPS_PROXY
- ~/.hermes/config.yaml：providers 配置
- /home/lee/bin/claude-glm：GLM token 硬编码在脚本中

## 注意事项
- .env 文件受 Hermes security.redact_secrets 保护，需手动编辑
- Claude Code v2.x 强制 OAuth 登录，不能仅凭 API key
- GLM-4.6 有深度推理机制，会消耗较多 thinking tokens
