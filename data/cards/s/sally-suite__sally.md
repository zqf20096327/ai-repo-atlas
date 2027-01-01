# sally-suite/sally

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sally-suite/sally) · [官网](https://www.sally.bot) · 组织维护 · 中文 README

**企业自托管 AI 办公工作台：Agent 直接读写 Office/WPS/OnlyOffice 文档**

面向企业与团队的自托管 AI 工作空间：一个 agent 核心接入多种界面——Office/WPS/OnlyOffice 侧边栏插件、浏览器工作区（服务端批处理 docx/xlsx/pptx）、OnlyOffice 人机同文档实时协同编辑、Electron 桌面应用与 iOS/Android 移动端（可中继到桌面机）。基于 Docker Compose 一条命令部署（含 app + PostgreSQL + OnlyOffice），另提供无网络环境的离线安装包；数据存于自有 PostgreSQL，模型网关接 OpenAI 兼容 API、DeepSeek、Qwen、SiliconFlow 及内网 Ollama 本地模型，`/admin` 控制台提供用户、模型、agent、审计日志管理。代码按 GPL v3 开源，托管消费版不含在本仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 通过侧边栏插件直接读取并改写当前打开的 Word/Excel/PPT 文档，支持修订模式
- OnlyOffice 实时协同中 AI 以虚拟协作者身份 `@AI` 加入编辑，与人工编辑实时同步
- 三档 shell/文件权限（只读/工作区写/完全访问），完全访问默认关闭且需 Landlock 沙箱
- Skills（SKILL.md）与 MCP 网关可接入 ERP/CRM 等内部系统

## 适用场景

- 在企业内网部署，让员工在已有的 Office/WPS 里用自然语言改文档
- 团队与 AI 共同实时编辑同一份文档，替代附件来回传
- 离线/气隙服务器上批量生成与规范化文档
- IT 集中管理模型配置、自定义 agent 与审计日志

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: **SALLY is an agent-powered AI workspace.** The agent doesn't just offer suggestions in a chat window — it **plans 
> L34: - 🏢 **Your intranet**: **one-command Docker deployment**, data stays on-prem, models can point at local LLMs, and I
> L135: - **Data stays on-prem**: files, conversations, and user data live in your own PostgreSQL and data volumes; the mo

## 星数曲线

```mermaid
xychart-beta
    title "sally-suite/sally 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `67ba2c3b8035` · [字段定义](../../DATASET.md)*
