# shisisishi/wechat-agent-bridge

⭐ 57 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/shisisishi/wechat-agent-bridge) · [官网](https://shisisishi.github.io/wechat-agent-bridge/) · 个人维护 · 中文 README

**微信/QQ/企微群聊本地只读转待办的桌面工作台，AI 提炼待办**

Windows 桌面应用，通过三种只读方式接入消息源：微信 4.x 本地数据库解码、QQ QQNT 数据库 SQLCipher 直读或 OneBot 11、企业微信官方回调/本地导出/粘贴提纯三路线，不登第三方协议、无发消息接口。从群聊中解析截止时间生成待办，支持本地 Ollama/LM Studio/vLLM 或 DeepSeek 等 OpenAI 兼容 API 做群聊提炼，另提供 14 个 MCP 工具、6 套皮肤、置顶浮窗与 GitHub 一键安全更新。需要 Python 3.10+，MIT 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微信/QQ/企微三端只读接入，不登第三方协议、零发消息接口
- 本地 Ollama / LM Studio / vLLM 与 DeepSeek 等 OpenAI 兼容 API 多引擎提炼
- 14 个原生微信 MCP 工具，可注册到 Claude Code / Codex 等 AI 编程助手
- GitHub 一键安全更新，更新前备份 .env 与本地数据库

## 适用场景

- 大学几十个课程群、班群通知里自动提炼 DDL 待办
- 职场人不登企微协议、无管理员权限也能同步群通知
- 不想上传聊天到云端，用本地模型离线提炼待办

## 场景标签

 · 领域:个人效率/桌面工具

## 证据(README 行号)

> L54: |🔒 **全平台本地只读 · 零发消息**|怕封号、怕聊天泄露、Windows 装 C 编译器太折腾|**微信 4.x 本地只读解码** + **QQ 零 C 编译器纯 Python SQLCipher 4 / 只读 OneBot
> L56: |🤖 **多引擎 AI 提炼**|群聊太长看不完，既想离线免费又想轻薄本高精准|**本地模型 + 云端 API 一键切换**：本机 **Ollama / LM Studio / vLLM**（30s 自动释显存）或 **DeepS

## 星数曲线

```mermaid
xychart-beta
    title "shisisishi/wechat-agent-bridge 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 61
    line [4, 17, 28, 34, 42, 45, 48, 51, 53, 54, 56, 56]
```

2026-12-04 4 → 2026-12-17 56（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `59769e00e4d2` · [字段定义](../../DATASET.md)*
