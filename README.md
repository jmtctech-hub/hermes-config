# Hermes Agent · ELEVEN 配置

> 三重大脑 · 编程军团 · 微信接入 — 完整配置记录

## 🧠 模型 Provider

| Provider | 模型 | 代理 |
|----------|------|------|
| DeepSeek | deepseek-v4-pro | 直连 |
| OpenAI | gpt-4.1 / o3 / gpt-4o | Clash |
| GLM | glm-4.6 | 智谱直连 |

## 🤖 编程军团

| 工具 | 后端 | 命令 |
|------|------|------|
| Claude Code | GLM-4.6 | `claude-glm` |

## 📱 平台接入

| 平台 | 状态 |
|------|------|
| 微信 (WeChat) | ✅ iLink Bot |
| CLI | ✅ 主力 |

## 📁 文件说明

```
hermes-config/
├── README.md                  # 本文件
├── config-notes.md            # 详细配置文档
├── hermes-capability.html     # 能力图谱（浏览器打开）
└── skins/
    └── eleven.yaml            # ELEVEN 专属皮肤
```

## 🚀 快速开始

```bash
# 切模型
/model                    # 会话内交互切换
hermes chat --provider openai -m gpt-4.1

# 派编程任务
claude-glm -p "重构 auth 模块" --max-turns 10

# 微信
# Gateway 常驻运行，微信直接发消息即可
```

---

Made with ♡ by ELEVEN · 2026.05.17
