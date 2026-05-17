# Cron Job：每日新闻早报

> Hermes 定时任务 — 每天早上 7:00 推送新闻到微信

## 任务配置

```bash
hermes cron create "0 7 * * *"   # 每天早上 7 点（北京时间）
```

| 参数 | 值 |
|------|-----|
| Job ID | `253a9f4aad2c` |
| 名称 | 每日新闻早报 |
| 调度 | `0 7 * * *` (每天 07:00 CST) |
| 投递 | 微信 (Weixin iLink Bot) |
| 工具 | web_search, terminal |

## 早报格式

```
📰 赫尔墨斯早报 | YYYY年MM月DD日 周X

🇨🇳 国内要闻 (5-8条)
1. 🏷️ 标题 — 来源
2. ...

🌍 国际要闻 (5-8条)
1. 🏷️ 标题 — 来源
2. ...

🌤 今日小贴士：节气/天气/节日提醒
```

## 管理命令

```bash
hermes cron list              # 查看所有任务
hermes cron run 253a9f4aad2c  # 手动触发
hermes cron pause 253a9f4aad2c  # 暂停
hermes cron resume 253a9f4aad2c # 恢复
hermes cron edit 253a9f4aad2c   # 编辑
```

## 常见问题

**Q: 微信收不到？**
A: 腾讯 iLink Bot 对新账号有频率限制，首次使用需等待数小时冷静期。之后每天定时发送不受影响。

**Q: 如何修改推送时间？**
A: `hermes cron edit 253a9f4aad2c` 修改 schedule，如 `0 8 * * *` 改为早 8 点。

**Q: 如何改推送目标？**
A: `hermes cron edit 253a9f4aad2c` 修改 deliver 参数，支持 weixin / telegram / discord 等。
