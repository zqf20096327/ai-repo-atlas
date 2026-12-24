# qarium/goga

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/qarium/goga) · 个人维护

**AI-SDLC 工程化平台：将开发流程编排为可复用的 agent 流水线**

面向软件开发团队的 AI 工程化框架，把规格驱动开发（SDD）流程封装为声明式 YAML 流水线：内置 specify→prototype→plan→build→accept 等六个开箱周期，阶段间通过 communication 检查点在人工介入与自主执行间切换；任意已安装的 CLI agent（Claude/Codex/Qwen/OpenCode 等）可按阶段指派，workflow 提供 16 个配置杠杆（loop、approve、env 等）；goga build 与 pipeline 在 Docker 容器内运行，支持工具包以 goga-tool-* 形式入共享目录。安装依赖 pipx 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 YAML 流水线，六个内置 SDD 周期（development/refinement/bugfix/patch/review/sync）
- 任意 CLI agent 按阶段可换（Claude、Codex、Qwen、OpenCode、Cursor 等）
- workflow 十六个配置杠杆：per-stage agent、loop、auto-approve、env、skills 等
- goga drift/tree-sitter 代码图校验声明 cell 与代码一致性

## 适用场景

- 把规格到交付的开发流程固化为团队可复用流水线
- 不同阶段使用不同 agent（如 codex 编写、claude 审查）
- 中断的流水线运行在同一项目分支上恢复续跑

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Goga turns engineering processes into reusable software. Define them as pipelines, package capabilities as tools, us
> L24: AI development without a framework collapses into uncoordinated agent runs — the cycle cannot be reproduced, there 
> L47: pipx install goga

## 星数曲线

```mermaid
xychart-beta
    title "qarium/goga 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-25 46 → 2026-12-24 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `59862bcf639d` · [字段定义](../../DATASET.md)*
