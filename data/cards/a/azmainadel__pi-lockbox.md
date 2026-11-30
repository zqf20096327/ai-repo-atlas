# azmainadel/pi-lockbox

⭐ 3 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/azmainadel/pi-lockbox) · [官网](https://www.npmjs.com/package/pi-lockbox) · 个人维护

**为 pi 编码代理提供不暴露给模型的密钥管理扩展**

pi 编码代理的扩展包（npm 包），用于向代理提供密码与 API 密钥而不让模型看到明文：任务需要凭据时以掩码提示请求用户输入，模型获得引用而非实际值；粘贴守护在密钥误入消息时于发送前拦截；命令输出或回复中出现的存储密钥以 [REDACTED: NAME] 形式替换；密钥存于仅用户可读的文件并在 24 小时后删除。通过 pi install 安装，重启 pi 或 /reload 生效，无需配置。README 说明该机制不能完全杜绝泄漏，代理命令仍可读取存储值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 掩码提示请求凭据，模型获得引用而非明文
- 粘贴守护在发送前拦截常见格式的密钥
- 输出脱敏：存储密钥以 [REDACTED: NAME] 替换
- 密钥仅存于用户可读文件，24 小时后自动删除

## 适用场景

- 让 pi 代理执行需要数据库 URL 的迁移任务时不泄漏凭据
- 误粘贴 API 密钥到聊天时被拦截
- 会话历史中不留密钥记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Give pi your passwords and API keys without giving them to the model.**
> L7: When pi needs a database URL or an API key, you type it into a locked box instead of the chat. The agent can still u
> L18: - **Ask instead of paste.** When a task needs a credential, pi asks for it in a masked prompt.

## 星数曲线

```mermaid
xychart-beta
    title "azmainadel/pi-lockbox 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-11-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f793da836d2a` · [字段定义](../../DATASET.md)*
