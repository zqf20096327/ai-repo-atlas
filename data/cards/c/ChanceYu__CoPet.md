# ChanceYu/CoPet

⭐ 47 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ChanceYu/CoPet) · 个人维护 · 中文 README

**实时响应 AI Agent 活动的本地桌面宠物应用**

基于 Tauri/Rust/React 构建的桌面宠物应用，通过 JSON hooks、插件或扩展接入 Claude Code、Codex、Cursor 等 8 个 Agent 的配置，将提示、思考、工具调用、等待与完成事件转化为宠物的实时动作与声音。数据本地存放于 ~/.copet，无遥测，事件服务器仅绑定 127.0.0.1 并使用 bearer token。macOS/Windows 提供安装包，Linux 需源码构建；宠物生成 Skill 依赖 Codex 的 image_gen 工具，仅限 Codex 使用。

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

- 对 8 个 Agent 的提示、工具调用、等待、完成、错误事件实时反应
- 支持导入 Codex 兼容的宠物包与 11 段式 MP3 音效包
- 本地优先：~/.copet 数据模型、原子写入、无遥测
- 事件服务器仅绑定 127.0.0.1、bearer token 鉴权与速率限制

## 适用场景

- 编码时让桌面宠物可视化 Agent 的运行状态
- 导入自定义角色包打造个人化桌面伴侣
- 为团队吉祥物生成会响应 Agent 活动的宠物

## 场景标签

 · 领域:桌面工具/开发者工具

## 证据(README 行号)

> L3:  A living desktop companion for every AI Agent.
> L10: Built with Tauri, Rust, and React. Lightweight, local-first, no cloud.
> L18: - Real-time pet reactions to Agent prompts, tool use, waiting, completion, and errors.

## 星数曲线

```mermaid
xychart-beta
    title "ChanceYu/CoPet 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-25", "2027-01-01"]
    y-axis "stars" 42 --> 48
    line [43, 44, 45, 46, 47, 46, 47, 47]
```

2026-12-03 43 → 2027-01-01 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0a171795ea7d` · [字段定义](../../DATASET.md)*
