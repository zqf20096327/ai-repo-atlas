# PicadoLabs/build-with-ai

⭐ 16 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/PicadoLabs/build-with-ai) · [官网](https://picadolabs.me) · 组织维护

**本地 CLI/MCP 工具：分阶段引导任意 AI 按工程步骤构建项目**

一个在终端本地运行的确定性提示引擎，将应用开发拆分为结构化顺序阶段：init 选择模板、next 生成注入上下文的提示并复制到剪贴板、done 记录架构决策到 context.json、export 生成文档并同步编辑器规则。状态保存在 .buildwithai/ 目录，通过 {{decisions.key}} 将决策注入后续提示以缓解上下文漂移。支持 12 个内置模板与自定义/远程模板，自带 MCP stdio 服务器与 BYOK 自主模式（含 --verify 闭环验证）。需 Node >= 22，默认零 API key 运行。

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

- 持久化决策记忆：context.json 存储决策并自动注入下游提示
- 12 个内置工作流模板，支持本地文件/HTTPS URL 自定义模板
- 原生 MCP 服务器与编辑器规则同步（.cursorrules、CLAUDE.md 等）
- BYOK 自主模式支持 7 个 provider 及 --verify 闭环验证

## 适用场景

- 用 ChatGPT/Claude 网页版分阶段开发完整应用而不丢失早期决策
- 在 CI 中无交互初始化项目工作流
- 让团队模板通过 URL 分发并离线复用
- 为 AI 编辑器自动同步项目架构规则文件

## 场景标签

`提示工程` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L29: `build-with-ai` solves this by breaking application development into structured, sequential engineering phases. It 
> L33: - **Zero API Keys & Zero Cost**: Runs 100% locally in your terminal. Works out of the box with web UIs (ChatGPT, Cl
> L36: - **AI Editor Ready**: Ships with a native Model Context Protocol (MCP) server and automatic editor rules synchroni

## 星数曲线

```mermaid
xychart-beta
    title "PicadoLabs/build-with-ai 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 17
    line [11, 12, 13, 14, 15, 16, 16]
```

2026-12-12 11 → 2027-01-02 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1780df60dc7b` · [字段定义](../../DATASET.md)*
