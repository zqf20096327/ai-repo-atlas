# qarium/goga

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-01 · [GitHub](https://github.com/qarium/goga) · 个人维护

**面向开发者的 AI-SDLC 框架：用流水线编排 CLI agent 开发流程**

Goga 是一个构建 Specification-Driven Development（SDD）流程的开源平台：将工程过程声明为 YAML 流水线，能力打包为 goga-tool-* 工具，任意已安装的 CLI agent（Claude、Codex、Qwen、OpenCode 等）可在各阶段被调用。内置六个流水线（development/refinement/bugfix/patch/review/sync），阶段可在 communication 检查点暂停为人工介入或自动执行；workflow 文件提供逐阶段 agent、循环、自动批准、环境变量等配置。构建与流水线运行通过 Docker 容器执行，需宿主可访问 Docker。通过 pipx 安装，goga connect 绑定 agent。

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

- 声明式 YAML 流水线，内置 6 个 SDD 周期，支持人工检查点与自主运行切换
- 任意已装 CLI agent 可按阶段调用，agent 可互换（goga connect）
- workflow 提供 16 个配置项：逐阶段 agent、loop、auto-approve、manual、skills、env 等
- goga drift/codegraph 用 tree-sitter 校验契约与代码的一致性

## 适用场景

- 把从 specify 到 accept 的开发流程固化为可复现流水线
- 不同阶段使用不同 agent（如 codex 编码、claude 评审）
- 多人团队共享统一的方法论与工具目录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open platform for building AI-SDLC.
> L9: Goga turns engineering processes into reusable software. Define them as pipelines, package capabilities as tools, us
> L24: AI development without a framework collapses into uncoordinated agent runs — the cycle cannot be reproduced, there 

## 星数曲线

```mermaid
xychart-beta
    title "qarium/goga 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-22", "2026-11-25", "2026-12-03"]
    y-axis "stars" 42 --> 47
    line [43, 44, 43, 44, 45, 46, 46]
```

2026-10-31 43 → 2026-12-03 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `2df524c3f9a4` · [字段定义](../../DATASET.md)*
