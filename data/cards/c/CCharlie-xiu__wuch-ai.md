# CCharlie-xiu/wuch-ai

⭐ 84 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/CCharlie-xiu/wuch-ai) · [官网](https://wuch-ai.net) · 个人维护 · 中文 README

**对话生成界面的画布应用：一句话在画布上流式长出 UI**

wuch-ai 是一个生成式 UI 应用：用户在右侧聊天面板输入自然语言，左侧画布流式渲染出图表、表格、滑块等可交互组件；控件就地更新，不需额外的模型往返。支持登录账户隔离的会话、记忆与知识条目检索、多模型多端点切换、附件与工具预算/上下文压缩。可 `bun run dev` 本地运行，也可部署到 Cloudflare Workers；无模型 key 时可跑 mock 上游或查看预制 demo 回放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成可交互 UI，画布流式渲染，控件就地编辑无需额外模型调用
- 支持多模型与 OpenAI 兼容 base URL/key 配置及本地代理解决 CORS
- 账户隔离的会话、记忆与知识条目索引检索
- 无 key 场景提供 mock 上游与 canned demo 回放

## 适用场景

- 用一句话生成销售分析页面或产品数据仪表盘并继续对话细化
- 本地部署一个自托管的生成式 UI 聊天应用
- 没有模型 key 时先通过 demo 回放了解交互流程

## 场景标签

`聊天机器人` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: No drag-and-drop builder, no hand-written frontend. One message in the chat pane; the left canvas streams and rende
> L27: |Natural language → interactive UI|Say “build a Q3 sales page” and charts, tables, and controls appear on the left|
> L74: 2. In the main UI, open Settings and fill an OpenAI-compatible base URL and API key

## 星数曲线

```mermaid
xychart-beta
    title "CCharlie-xiu/wuch-ai 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 83 --> 102
    line [101, 90, 85, 84, 84]
```

2026-11-27 101 → 2026-12-26 84（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c314bca4a560` · [字段定义](../../DATASET.md)*
