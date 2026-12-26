# ChanceYu/CoPet

⭐ 47 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ChanceYu/CoPet) · 个人维护 · 中文 README

**桌面宠物应用：实时呈现 AI Agent 的工作状态**

基于 Tauri/Rust/React 的桌面宠物应用，通过 JSON hooks、插件或扩展接入 Claude Code、Codex、OpenCode 等 8 个 Agent，把提示、思考、工具调用、等待与完成事件转换为宠物动画反应。本地优先运行于 127.0.0.1 的事件服务器需 bearer token 并限流；数据存储在 ~/.copet，无遥测。内置 21 只宠物，支持导入 Codex 兼容宠物包及配套音效包；macOS/Windows 提供安装包，构建需 Rust+pnpm。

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

- 通过 JSON hooks/插件接入 8 个 AI Agent 并实时反应其事件
- 内置 21 只宠物，支持导入 Codex 兼容宠物包
- copet-gen/copet-skill 生成自定义宠物与 11 段音效包
- 本地优先、无遥测，事件服务器仅绑定 127.0.0.1 且带 token 鉴权

## 适用场景

- 开发时用桌面宠物直观查看 AI Agent 的运行状态
- 为自己设计的角色制作会响应 Agent 活动的桌面宠物
- 给不同 Agent 状态配置提示音效

## 场景标签

 · 领域:桌面工具/开发辅助

## 证据(README 行号)

> L3:  A living desktop companion for every AI Agent.
> L40: - Real-time pet reactions to Agent prompts, tool use, waiting, completion, and errors.
> L110: Prerequisites: Rust, Node.js with pnpm. Runs on macOS (primary), Windows, and Linux.

## 星数曲线

```mermaid
xychart-beta
    title "ChanceYu/CoPet 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 42 --> 48
    line [43, 44, 45, 46, 47, 46, 47, 47]
```

2026-11-27 43 → 2026-12-26 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `419e555fc8e3` · [字段定义](../../DATASET.md)*
