# mobiledevloperlab/nimotecode

⭐ 24 · JavaScript · 推送 2026-12-25 · [GitHub](https://github.com/mobiledevloperlab/nimotecode) · [官网](https://nimotecode.com/) · 组织维护

**Android/iOS 移动 IDE：SSH 工作区、编辑器、终端、Git 与 AI Agent**

面向本地与 SSH 项目的移动开发工作区，提供四种模式：IDE（文件浏览、拆分编辑器、搜索）、AI（Chat、内置 Agent、MCP 工具、外部 ACP Agent）、终端（构建与交互式 CLI）、Host（断连后恢复远程会话）。AI 部分为可选项，需用户自备 provider 与凭据；免费版含基础 Git、LSP、每日 10 次内置 Agent 任务，Host 会话与高级调试等需 Pro。支持 Android 本地无 root Linux（Ubuntu/Debian/Alpine/Kali），iOS 无本地 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种工作区模式：IDE、AI、终端、Host 远程恢复
- 内置 Agent 支持 MCP 工具接入与调用审批
- 通过 SSH 在主机终端运行 Claude Code、Codex 等 Agent CLI
- Android 无 root 本地 Linux（Ubuntu/Debian/Alpine/Kali）

## 适用场景

- 在手机或平板上通过 SSH 继续开发电脑上的项目
- 委派 AI Agent 修改代码后在移动端审查 diff 并审批
- 在支持的 Android 设备上本地运行 Linux 开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: NimoteCode is a **mobile IDE for local and SSH projects**. Browse source files, make an edit, run project commands 
> L44: |**Work with AI in context**|AI Chat, the built-in Agent, MCP tools and compatible external ACP agents.|
> L146: Connect your own provider and credentials. **Model credits and provider subscriptions are separate from NimoteCode

## 星数曲线

```mermaid
xychart-beta
    title "mobiledevloperlab/nimotecode 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-24", "2026-12-26"]
    y-axis "stars" 17 --> 25
    line [18, 19, 20, 21, 22, 23, 24]
```

2026-11-27 18 → 2026-12-26 24（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d1f4bbd62cc9` · [字段定义](../../DATASET.md)*
