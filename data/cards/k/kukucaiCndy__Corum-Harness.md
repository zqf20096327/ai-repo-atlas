# kukucaiCndy/Corum-Harness

⭐ 113 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kukucaiCndy/Corum-Harness) · 个人维护 · 中文 README

**把 DeepSeek Harness Agent 运行时产品化的桌面 Agent 应用**

以 dsh 运行时内核为底座、Electron 为桌面承载层，加上 54 个自研插件与默认配置，构成开箱即用的 Agent 产品。提供多 Agent 编排（子 Agent 在独立 git worktree 工作并自动集成）、指挥模式、Agent 预设、记忆底座、MCP 集成、技能库、编程工作台（Monaco 编辑器+文件树+终端）等能力，面向编程场景与通用 Agent 场景。采用 open core 模式：任务模式开源，项目模式与 4 个云插件闭源。支持第三方插件开发（plugin-sdk 已上 npm），Node 22.19+/pnpm 11.7 环境运行。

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

- 多 Agent 编排：orchestrate 声明式 fan-out，子 Agent 在独立 git worktree 中工作并自动集成
- 内置浏览器与浏览器自动化工具面，Agent 可拉起/导航/关闭页面
- MCP 服务管理与授权，工具自动装配进 Agent；支持 Ollama 等本地 provider
- 插件 SDK 已上 npm，npx corum-plugin-init 脚手架可直接创建第三方插件

## 适用场景

- 在桌面端用编程工作台让 Agent 完成代码调研、修改与验收
- 通过指挥模式让一个技术负责人 Agent 带多个子 Agent 分工完成技术任务
- 配置本地 Ollama 或云端模型接入 Agent 应用
- 开发第三方插件扩展宿主的 UI 区域与 Agent 工具

## 场景标签

`多智能体` `浏览器自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L24: Corum Harness 把 DeepSeek Harness 从一个 **Agent 运行时**，扩展成一个**可直接使用的 Agent 产品**：
> L6:  通用 Agent 软件 ——把 agent loop、工具系统、多 Agent 编排、记忆、技能打包成开箱即用的产品，

## 星数曲线

```mermaid
xychart-beta
    title "kukucaiCndy/Corum-Harness 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 103 --> 114
    line [104, 106, 107, 109, 110, 111, 112, 113, 113]
```

2026-11-19 104 → 2026-12-18 113（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `291067779e0f` · [字段定义](../../DATASET.md)*
