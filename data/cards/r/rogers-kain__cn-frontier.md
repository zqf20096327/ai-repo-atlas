# rogers-kain/cn-frontier

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/rogers-kain/cn-frontier) · 个人维护 · 中文 README

**给国产模型组队加复核门禁的交付质量层，接入现有助手**

一个面向纯国产大模型（DeepSeek/千问/GLM/Kimi 等）的任务交付质量层：不改聊天壳，通过 CLI、dsh 桌面插件、WorkBuddy 插件、11 个 MCP Tools 等形式挂进用户已有的宿主。核心机制包括：任务改写为 JS 函数体后在 QuickJS WASM 沙箱实算、锁定测试基线并要求退出码与哈希证据、由另一底层家族模型盲审复核、按 7 类专长路由精挑最多 3 家上场。运行需 Node.js ≥22 与 pnpm 构建，模型侧需自备 API Key 或本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QuickJS WASM 沙箱隔离实算，替代模型心算表格类任务
- 跨家族盲审：另一底层家族只看需求+diff+测试日志复核
- 按 7 类专长路由，单题最多调用 3 个独立家族
- 内置 7 个国产家族画像 + 本地 Ollama/vLLM，profiles 按 JSON Schema 扩展

## 适用场景

- 只有国产模型 Key 时给带表格的计算/排班任务加复核门禁
- 把复核层挂进 WorkBuddy/OpenCode/dsh/Cline 等现有宿主
- 用离线脚本复现 648 组实测数据验证交付率与成本

## 场景标签

`模型评测` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: > **`cn-frontier` 专治这三件事——不造新聊天壳、不搬家，直接挂进你正在用的 `dsh` / `WorkBuddy` / `OpenCode` / `Cline` / 任意 MCP：集各家所长，从多家里按专长精挑最多
> L170: 通过**通用标准层（CLI + 11 个 MCP Tools + 5 个 MCP Prompts + Markdown Rules）+ 宿主导出器**适配现有生态：
> L142: - **单题最多动态调用 3 个独立家族**：即使你配齐 7 个甚至更多家族，路由层会先按 7 类专长（`code` / `plan_tool` / `long_context` / `extract` / `audit_str

## 星数曲线

```mermaid
xychart-beta
    title "rogers-kain/cn-frontier 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 178
    line [4, 54, 87, 140, 154, 156, 159, 160, 163, 163]
```

2026-12-21 4 → 2026-12-31 163（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b2a5d814a51c` · [字段定义](../../DATASET.md)*
