# weeform/agent-harness

⭐ 10 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/weeform/agent-harness) · 个人维护 · 中文 README

**为四个编码 Agent 统一渲染规则、技能与命令的配置框架**

一个跨 Agent 的上下文工程与行为治理框架：在 canonical/ 中一次性编写规则、技能、命令与角色 Agent，由 bin/harness 引擎经 adapters/ 渲染部署到 Claude Code、OpenCode、Codex CLI 和 DeepSeek Harness 四种格式。包含 17 个记忆模块、5 个技能、14 个命令、4 个角色 Agent，一次构建产出 189 个文件。提供 build/doctor/deploy 命令与 19 模块 408 测试的验证套件，CI 在 Ubuntu 与 Windows 上运行。作者注明这是个人在用配置的公开版本，个人部分以模板形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一事实源（canonical/）渲染到四个编码 Agent 的适配器架构
- build/doctor/deploy 命令链与 408 个测试的可验证构建
- 17 记忆模块 + 5 技能 + 14 命令 + 4 角色 Agent 的内容体系
- CI 在 Ubuntu/Windows 双平台运行构建与测试

## 适用场景

- 同时使用多个编码 Agent 时避免手工维护多份重复规则
- 为个人编码 Agent 建立行为约束与工作流编排
- 参考其设计文档学习上下文工程与 Agent 治理的实践案例

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A cross-agent framework for context engineering, behavioral governance and workflow
> L16: device values leak, and nothing is verifiable. This repository keeps **one source of truth** for
> L18: `adapters/`, built, checked and deployed by `bin/harness` — and renders it for four agents:

## 星数曲线

```mermaid
xychart-beta
    title "weeform/agent-harness 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 11
    line [6, 8, 10, 10]
```

2026-12-30 6 → 2027-01-02 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7b2f9ea88aea` · [字段定义](../../DATASET.md)*
