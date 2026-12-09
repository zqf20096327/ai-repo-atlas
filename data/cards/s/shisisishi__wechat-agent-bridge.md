# shisisishi/wechat-agent-bridge

⭐ 42 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/shisisishi/wechat-agent-bridge) · [官网](https://shisisishi.github.io/wechat-agent-bridge/) · 个人维护 · 中文 README

**给微信重度用户本地提炼群聊待办的 Windows 桌面工作台**

面向 Windows 10/11 的本地开源待办工作台：只读解析本机 PC 微信 4.x 的 SQLCipher 数据库，经规则去噪后由 LLM 提炼成待办，SQLite 存储并以桌面工作台、置顶浮窗、悬浮球三种形态展示，支持截止时间解析与提前预警。AI 后端可在本地 Ollama/LM Studio/vLLM 与 DeepSeek/OpenAI 兼容 API 间切换，另提供 14 个 MCP 工具供 Claude Code 等 Agent 注册调用。源码运行，需 Python 3.10+ 与 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地只读解码微信 4.x 数据库，不登账号、不注入进程、聊天不出电脑
- 本地模型与云端 API 双引擎切换，跑完自动卸载显存
- 14 个 MCP 工具一键注册到 Claude Code / Codex / Antigravity
- 4 套皮肤与桌面/浮窗/悬浮球三形态

## 适用场景

- 把几十个课程群里的作业 DDL 自动提炼成待办清单
- 离线环境下用本机 Ollama 提炼群聊任务
- 通过 Claude Code 等 Agent 直接查询/操作微信待办
- 手机端通过隔离 HTTPS 端口同步查看待办

## 场景标签

 · 领域:效率工具/桌面应用

## 证据(README 行号)

> L4: 100% 本地开源的 Windows 微信实时待办工作台与 AI 桥接工具
> L27: |🤖 **双引擎 AI**|群聊太长看不完，既想离线免费又想高精度|**本地模型 + 云端 API 自由切换**：一键接本机 **Ollama / LM Studio / vLLM**（跑完自动释显存），或直连 **DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "shisisishi/wechat-agent-bridge 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1 --> 45
    line [4, 17, 28, 34, 42]
```

2026-12-04 4 → 2026-12-09 42（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `59a1b8960cf3` · [字段定义](../../DATASET.md)*
