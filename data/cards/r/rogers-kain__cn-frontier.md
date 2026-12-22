# rogers-kain/cn-frontier

⭐ 54 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/rogers-kain/cn-frontier) · 个人维护 · 中文 README

**让只用国产模型的 AI 编码助手交付更可靠的质量门禁层**

面向只能使用 DeepSeek/千问/智谱/Kimi 等国产模型的开发者，cn-frontier 以 CLI、dsh 原生插件、7 个 MCP Tools 与 5 个 Prompts 的形式挂进 WorkBuddy/OpenCode/Cline 等现有宿主，不另造聊天壳。核心机制：把带表格任务的改写为 JS 函数体在本机 QuickJS WASM 沙箱实算、代码任务锁定测试基线并要求真实退出码与文件哈希、再由另一底层家族只看需求与 diff 盲审；路由层按 7 类专长最多精挑 3 家上场。限制：实测聚焦可精确验算的封闭任务，未覆盖大型遗留代码重构与开放式长文。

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

- QuickJS WASM 隔离沙箱实算表格类任务，替代模型心算
- 跨家族盲审：换另一底层家族只看需求 + diff + 测试日志
- 按 7 类专长动态路由，单题最多调用 3 个独立家族
- 以 CLI + MCP Tools/Prompts + 宿主导出器接入 dsh/WorkBuddy/OpenCode/Cline/Claude Code

## 适用场景

- 只有国产模型 API Key 时给编码助手加质量门禁
- 代码评审流程锁定测试基线并做异源盲审
- 带表格的结算/排班/SLA 类任务交给沙箱精确计算

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: > **`cn-frontier` 专治这三件事——不造新聊天壳、不搬家，直接挂进你正在用的 `dsh` / `WorkBuddy` / `OpenCode` / `Cline` / 任意 MCP：集各家所长，从多家里按专长精挑最多
> L131: - **模型池无限扩展**：`profiles/` 按 JSON Schema 动态加载，零改核心代码即可新增家族或同家族多尺寸（`flash` + `pro`）。目前仓库已内置 **7 个国产家族 + 1 个本地未知权重**：
> L162: 通过**通用标准层（CLI + 7 个 MCP Tools + 5 个 MCP Prompts + Markdown Rules）+ 宿主导出器**适配现有生态：

## 星数曲线

```mermaid
xychart-beta
    title "rogers-kain/cn-frontier 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 59
    line [4, 54]
```

2026-12-21 4 → 2026-12-22 54（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `61630e2692f4` · [字段定义](../../DATASET.md)*
