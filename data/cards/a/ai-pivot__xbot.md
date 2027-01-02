# ai-pivot/xbot

⭐ 15 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ai-pivot/xbot) · [官网](https://ai-pivot.github.io/xbot/) · 组织维护 · 中文 README

**自托管多渠道 AI Agent 服务器，带 Web UI 与沙箱工具执行**

以 Go 编写的自托管 AI Agent：用户在自己服务器上运行，通过 Web UI（主界面）、飞书或终端渠道驱动同一 agent。内置 Shell、文件读写、网页搜索、定时任务、子 agent、插件等工具，支持多轮会话、流式进度、模型选择器、git 面板与内置终端；插件系统提供视图/面板/工具/钩子/渠道扩展，支持全局与会话级 MCP 服务器，多租户共享管理员配置的同一 LLM。数据留在自有服务器。安装脚本一键部署二进制+Web UI+内置插件，支持 systemd 服务模式与国内 CDN 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web UI 为主界面：会话、流式进度、文件预览、git 面板、内置 PTY 终端
- 内置工具集：Shell/文件/Web 搜索/定时任务/子 agent/多模态图片输入
- 飞书/终端/Web 多渠道共享同一 agent 与 LLM 配置
- 扩展机制：Skills、SubAgents、群聊讨论、MCP（stdio+HTTP）、Hooks

## 适用场景

- 团队自托管共享 LLM 配置的 agent 服务，数据不出服务器
- 通过飞书机器人在工作流中调用带工具的 agent
- 在浏览器中让 agent 执行 shell、读写文件、搜索网页等任务
- 用插件与 MCP 按需扩展 agent 能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: **xbot** is a self-hosted AI agent you run on your own server and drive from the
> L25: The **Web UI is the primary surface**: sessions and live streaming, file
> L192: - **MCP** — global and per-session MCP servers (stdio + HTTP), pooled across sessions

## 星数曲线

```mermaid
xychart-beta
    title "ai-pivot/xbot 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a49122d493f2` · [字段定义](../../DATASET.md)*
