# babyvibe/deplao-builder

⭐ 280 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/babyvibe/deplao-builder) · [官网](https://deplaoapp.com/) · 个人维护 · 中文 README

**多账号 Zalo/Facebook/Telegram 桌面运营台：CRM、营销、ERP 与 AI 助手**

基于 Electron + React 的桌面应用，将多个 Zalo、Facebook、Telegram 账号收进统一工作区，提供统一收件箱、CRM 与营销活动、拖拽式工作流自动化、POS/发货/支付集成、报表与内部 ERP。数据本地存储于 SQLite，支持 Boss↔Employee 多机协作（REST API + Socket.IO）。AI 部分：回复建议、聊天问答、消息分类与 24/7 自动回复，AI 网关走 9router、OpenRouter 或直连 OpenAI/Claude/Gemini。未代码签名，首次启动会被操作系统拦截，需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号统一收件箱（Zalo/Facebook/Telegram Bot/Telegram User）
- 拖拽式工作流编辑器，可与 AI copilot 对话生成流程并模拟测试
- Public API v1 提供 ~300 个操作，支持插件 App（@deplao/plugin-sdk）
- 本地 SQLite 存储 + Cloudflare R2 / Google Drive 加密备份

## 适用场景

- 网店销售团队通过 Zalo/Facebook/Telegram 接单和客服
- 多个员工同时处理多个客户账号的收件箱
- 用工作流与 AI 实现消息分类和 24/7 自动回复
- 通过 API/webhook 把聊天渠道接入自有系统

## 场景标签

`工作流自动化` `AI 助手` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L6: CRM · Marketing · ERP · POS · Workflow · AI Assistant — all in one unified workspace
> L240: - 🤖 **AI Assistant** - reply suggestions, in-chat AI Q&A, message classification and 24/7 auto-replies

## 星数曲线

```mermaid
xychart-beta
    title "babyvibe/deplao-builder 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 251 --> 282
    line [255, 256, 257, 259, 260, 262, 263, 253, 267, 268, 270, 271, 272, 274, 275, 277, 279, 280, 280]
```

2026-10-27 255 → 2026-11-29 280（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ab796b3e04eb` · [字段定义](../../DATASET.md)*
