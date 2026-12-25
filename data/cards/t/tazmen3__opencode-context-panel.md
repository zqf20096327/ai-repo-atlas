# tazmen3/opencode-context-panel

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tazmen3/opencode-context-panel) · 个人维护

**OpenCode Desktop 的上下文用量与压缩控制插件**

为 OpenCode Desktop 提供上下文面板的独立插件：按类别（消息、工具、系统提示、AGENTS.md、skills、MCP 等）显示上下文占用，用滑块设定 10–95% 的自动压缩阈值并可手动立即压缩，同时统计活跃时间、写入速度、首 token 等待、缓存命中与成本。通过 git clone 后运行 node install.mjs 安装，需 OpenCode Desktop 2.6+ 与 Node.js；界面 API 仍为实验性，更新可能导致插件失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按类别拆分显示上下文占用与剩余空间
- 滑块设置自动压缩阈值（10–95%）并支持手动压缩
- 性能统计：写入速度、首 token 等待、近 40 次回复速度、缓存与成本
- 支持本地 llama.cpp 服务的 Qwen 模型接入与英/法双语界面

## 适用场景

- 查看 OpenCode 会话中上下文被哪些内容占满
- 自定义压缩触发阈值避免过早丢失上下文
- 统计本地/托管模型的响应速度与会话成本

## 场景标签

 · 领域:AI 开发工具/插件

## 证据(README 行号)

> L5: See what fills your context, choose when OpenCode compacts it, and check how fast your model really is. Inspired by 
> L12: - **Context by category**: messages, tools, system prompt, AGENTS.md, skills, MCP, free space.

## 星数曲线

```mermaid
xychart-beta
    title "tazmen3/opencode-context-panel 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-24 5 → 2026-12-25 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e21c65495fa2` · [字段定义](../../DATASET.md)*
