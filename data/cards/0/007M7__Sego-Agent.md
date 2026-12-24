# 007M7/Sego-Agent

⭐ 22 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/007M7/Sego-Agent) · 个人维护 · 中文 README

**给 AI 生成代码做独立审查与证据核验的 CLI 工具**

在 AI 编码工具（Claude Code、Codex、Cursor 等）生成代码之后运行的审查层：对显式圈定的变更执行受限的模型审查与确定性证据校验，产出可复查的结构化工件并持久化到 .sego/reviews/。五阶段管线含 diff 预检、提示构建、模型调用、三级解析与证据门；零发现不等于通过，未验证项被显式保留。面向使用 AI 编码工具、需要二次审查的开发者与非开发者用户。集成层（sidecar 协议、JSON Schema、技能包）标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 五阶段审查管线：范围预检→提示构建→模型调用→三级解析→Evidence Gate
- 证据门确定性校验每条 finding 的引用位置，产出 verified/unverified 等状态
- 审查工件持久化到 .sego/reviews/（JSON/Markdown/append-only 索引）
- 纯 Rust 实现九个 crate，默认只读权限与 Safety Lock 静态扫描

## 适用场景

- AI 编码工具写完代码后做独立二次审查
- 为 AI 代码变更留存可复查的审查证据与覆盖记录
- 无法自行复核代码的 vibe coding 用户做验收参考

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: Sego is not another AI coding tool, nor an IDE. It works **after** AI coding tools (Claude Code, Codex, Cursor, etc
> L48: |**`api`**|LLM HTTP clients & provider abstraction, SSE streaming, prompt cache|`Client` · `MessageRequest` · promp
> L60: |**Review Engine**|diff collection → prompt construction → model review → parsing → evidence gate → persistence|`Re

## 星数曲线

```mermaid
xychart-beta
    title "007M7/Sego-Agent 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b0763930a8f4` · [字段定义](../../DATASET.md)*
