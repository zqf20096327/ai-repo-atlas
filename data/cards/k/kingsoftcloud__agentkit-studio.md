# kingsoftcloud/agentkit-studio

⭐ 15 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kingsoftcloud/agentkit-studio) · [官网](https://kingsoftcloud.github.io/agentkit-studio/) · 组织维护 · 中文 README

**面向开发者构建与管理 Agent 的 DSH 插件及桌面工作台**

作为公开 DeepSeek Harness 宿主的产品插件，提供 Agent 编写与修订版编辑（绑定模型、MCP、Skill、知识与记忆）、本地会话、资源发现与生命周期管理、构建/部署/自动化、插件市场与安装后能力检查。代码含兼容补丁、测试与打包脚本，不内嵌 DSH 源码树或用户凭据；需配合 CONTRIBUTING.md 声明的锁定 DSH 宿主版本运行，云功能需 AgentEngine 控制平面与凭据。提供 macOS/Windows 桌面构建与中英双语文档站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 创建与基于修订版的编辑，支持模型、MCP、Skill、知识、记忆绑定
- 支持 Studio、Codex、StarOrigin Harness 三种运行时的原生会话
- 带官方精选捆绑包的 DSH 插件发现与安装后能力检查
- macOS/Windows 桌面端含运行时统计的独立隐私控制

## 适用场景

- 在 Harness Web 或桌面端编写、编辑和管理 Agent
- 对 Agent 资源进行发现、生命周期与部署操作
- 浏览与验证 DSH 插件市场并安装官方捆绑包
- 需要中英双语文档的开发与发布工程流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: AgentKit Studio is a product plugin for the public DeepSeek Harness host. It provides Agent authoring, resource mana
> L16: - Build, deployment, automation, channel, and operational surfaces through typed Host APIs.
> L28: Cloud features require a compatible AgentEngine control plane and credentials configured in the Host. A local test 

## 星数曲线

```mermaid
xychart-beta
    title "kingsoftcloud/agentkit-studio 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-31"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-02 12 → 2026-12-31 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `87aed673034a` · [字段定义](../../DATASET.md)*
