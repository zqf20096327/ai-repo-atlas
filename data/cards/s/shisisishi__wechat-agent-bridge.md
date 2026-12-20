# shisisishi/wechat-agent-bridge

⭐ 60 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/shisisishi/wechat-agent-bridge) · [官网](https://shisisishi.github.io/wechat-agent-bridge/) · 个人维护 · 中文 README

**本地只读提取微信/QQ/企微群消息，AI 提炼为待办工作台**

面向学生与职场用户的 Windows/macOS 桌面应用：只读解析本机微信 4.x、QQNT 与企业微信消息数据库（不登第三方协议、零发消息接口），用 LLM 将群聊消息提炼去重为结构化待办。提供 PySide6 桌面工作台、置顶浮窗与悬浮球三形态、6 套皮肤、Ctrl+K 命令面板、SSE 手机 PWA 同步、14 个微信 MCP 工具与 GitHub 一键更新器。AI 提炼支持本地引擎与云端 API 切换，聊天数据库留在本地；macOS 版不支持微信本地密钥直读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三平台严格只读引擎：微信 4.x 本地解码、QQ 纯 Python SQLCipher 直读、企微三条合规只读路线
- 多引擎 AI 提炼：本地 Ollama/LM Studio/vLLM 与 DeepSeek/OpenAI 兼容 API 一键切换
- PySide6 桌面工作台 + 置顶浮窗 + 悬浮球，6 套同步皮肤与 Ctrl+K 命令面板
- 14 个微信 MCP 工具与内置 GitHub 一键安全更新（保留 .env 与本地数据库）

## 适用场景

- 把几十个微信课程群、QQ 班群里的 DDL 和通知自动提炼成待办清单
- 职场中只读同步企业微信群通知，不碰公司数据库也不发消息
- 无独显轻薄本上改用云端 API 提炼，或完全离线用本地模型跑
- 通过 MCP 工具让 Claude Code 等 Agent 读取微信待办数据

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: 本地优先、严格只读、MIT 开源的 **微信 + QQ + 企业微信三端融合**极速待办工作台与 AI 桥接工具（Windows 10/11 + macOS）
> L59: |🤖 **多引擎 AI 提炼**|群聊太长看不完，既想离线免费又想轻薄本高精准|**本地模型 + 云端 API 一键切换**：本机 **Ollama / LM Studio / vLLM**（30s 自动释显存）或 **DeepS
> L121: |**本地部署 · Ollama**|`qwen2.5:7b` / `qwen3:8b`|100% 本机离线（`127.0.0.1`）|完全免费、零联网，跑完 30s 自动卸载显存|

## 星数曲线

```mermaid
xychart-beta
    title "shisisishi/wechat-agent-bridge 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 65
    line [4, 17, 28, 34, 42, 45, 48, 51, 53, 54, 56, 57, 58, 60]
```

2026-12-04 4 → 2026-12-20 60（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e34f14c26262` · [字段定义](../../DATASET.md)*
