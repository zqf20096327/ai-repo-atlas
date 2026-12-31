# aware-aeco/aware

⭐ 10 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/aware-aeco/aware) · 组织维护

**AECO 领域的开源 agentic 框架：把软件变成纯文本 agent**

AWARE 提供一个框架，将任意软件转化为 agent——由技能（skills）与命令组成，用户的终端 AI 作为运行时来执行组合后的纯文本应用（plain-text apps）。仓库包含愿景文档（decalog/manifesto）、核心规范（agent-spec/app-spec/cli-spec）、84 个已注册 agent（35 个手写 + 49 个从 vendor SDK 自动生成），以及 Rust 编写的 aware CLI（v0.194.0，发布于 npm）。提供从 NuGet/npm/OpenAPI 等生成 agent 的构建器，并为 Tekla/Revit/Rhino/SketchUp 等桌面宿主提供 sidecar。winget/brew 安装包尚在规划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 84 个已注册 agent，含 --from-nuget/--from-npm/--from-openapi 等自动生成器
- 为 Tekla/Revit/Rhino/SketchUp 提供桌面宿主 sidecar（cli-tekla 等）
- Rust CLI 发布于 npm，附 curl 与 PowerShell 安装脚本
- 七端到端示例应用与三篇核心规范文档

## 适用场景

- 把现有 AECO 软件（Tekla/Revit 等）封装为可组合的 agent
- 用终端 AI 运行以纯文本文件形式分发的应用
- 从 vendor SDK 自动生成新 agent 并注册到索引

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: AWARE is the open framework that turns any software into an **agent** — skills + commands your existing AI can compo
> L27: ├── 10-core/                # agent-spec · app-spec · cli-spec · cli-roadmap · runtime contracts
> L46: The `aware` CLI is live at **v 0.194.0 ** (Rust), published to npm as **`@aware-aeco/cli`**, with curl + PowerShell

## 星数曲线

```mermaid
xychart-beta
    title "aware-aeco/aware 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9cfe6c94d09d` · [字段定义](../../DATASET.md)*
