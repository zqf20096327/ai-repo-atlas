# kukucaiCndy/Corum-Harness

⭐ 111 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/kukucaiCndy/Corum-Harness) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的桌面 Agent 产品发行版**

将 DeepSeek Harness（dsh）Agent 运行时内核产品化为 Electron 桌面应用：继承底座的 agent loop、工具系统、多 Agent 编排、记忆与 MCP 集成，附加 38 个自研插件与默认配置，落地形态为编程工作台（Monaco 编辑器 + 文件树 + 终端 + 对话区）。采用 open core 模式，仓库仅含任务模式，项目模式已迁至独立闭源仓；打包链路当前面向 macOS Apple Silicon。环境要求 Node 与 pnpm，从源码启动或打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- orchestrate 声明式多 Agent 编排，子 Agent 在独立 git worktree 工作并自动集成
- 指挥模式：指挥者恒只读，三阶段调研与亲自验收 diff
- MCP 服务管理与授权，工具自动装配进 Agent；支持 Ollama 等本地 provider
- 第三方插件机制：dsh.bundle 分发 + cordis.patch.yml 挂载，提供 plugin-sdk 脚手架

## 适用场景

- 在桌面端使用编程助手完成编码任务
- 用多 Agent 编排拆解并并行处理开发任务
- 接入 Ollama 本地模型在本地运行 Agent
- 开发第三方插件扩展宿主能力与 UI 区域

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: Corum Harness 把 DeepSeek Harness 从一个 **Agent 运行时**，扩展成一个**可直接使用的 Agent 产品**：
> L21: dsh 运行时内核 + Electron 桌面承载层 + 38 个自研插件 + 一套默认配置。
> L224: |角色|Agent 运行时内核|Agent 产品发行版|

## 星数曲线

```mermaid
xychart-beta
    title "kukucaiCndy/Corum-Harness 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 87 --> 113
    line [89, 101, 102, 103, 104, 106, 107, 109, 110, 111, 111]
```

2026-11-07 89 → 2026-12-07 111（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7663bcbedd93` · [字段定义](../../DATASET.md)*
