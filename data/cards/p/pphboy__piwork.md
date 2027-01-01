# pphboy/piwork

⭐ 60 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/pphboy/piwork) · [官网](https://pphboy.github.io/piwork/) · 组织维护 · 中文 README

**给开发者的可移植 AI 工作区：让 AI 构建并运营应用**

Piwork 将 AI 应用的构建、运行、运营与演进封装进一个可移植的 AI 工作区。Work 由三部分组成：基于 Pi Agent SDK 的 Harness（agent 运行时，可通过 Skills 与 Pi Packages 扩展）、运行在其中的应用 Service，以及保存对话、文件、数据与环境配置的 Workspace。整个 Work 可导出为 .work 文件，在其他 Piwork 安装上导入并继续。提供 Windows/Linux 桌面启动器与 Linux Core/CLI，当前处于 preview 阶段，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Work 将应用、环境、文件、数据、对话与配置保持在一起
- 整个 Work 可导出为 .work 文件并在其他安装导入继续
- Harness 基于 Pi Agent SDK，可通过 Skills 与 Pi Packages 扩展
- 支持接入兼容的开源 web 应用而非从零重建

## 适用场景

- 描述想法让 AI 构建一个可运行的应用
- 把已有开源 web 应用整合进 Work，由 AI 添加功能
- 将完整工作环境打包给他人继续使用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L49: - **Harness** — The AI agent runtime, built on Pi Agent SDK and extensible through Skills and Pi Packages.
> L53: Together, they let AI work with real applications, not just produce text or code.

## 星数曲线

```mermaid
xychart-beta
    title "pphboy/piwork 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 57 --> 62
    line [58, 61, 60, 59, 60, 60]
```

2026-12-17 58 → 2027-01-01 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `07b70f24b014` · [字段定义](../../DATASET.md)*
