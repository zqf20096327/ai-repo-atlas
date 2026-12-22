# subshell-ai/subshell

⭐ 24 · TypeScript · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/subshell-ai/subshell) · [官网](https://subshell.sh) · 组织维护

**自托管仪表板：跨设备访问与管理终端 coding agent**

开源、自托管的交互式 coding agent 仪表板：在本机或已注册节点上运行 Claude Code、Codex 等 agent CLI，从浏览器或桌面客户端访问。内置插件支持十余种 agent CLI 与普通终端/SSH 会话，通过插件 API 可扩展；会话按 workspace 组织，可与他人共享查看/编辑权限；内置 MCP 服务器支持跨 agent 通信与加密通道。安装方式包括安装包、CLI、Docker 与 Proxmox LXC。采用两个开源许可证，可自由自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置插件支持 Claude Code、Codex、Gemini CLI、Qwen Code 等 agent CLI 及终端/SSH 会话
- Server/Client 架构：跨机器注册节点运行 agent，浏览器或桌面客户端访问
- workspace 会话组织、会话拖拽迁移与多用户共享访问
- 内置 MCP 服务器提供跨 agent 通信、加密通道与 helper 会话

## 适用场景

- 在一台服务器上集中托管多个 coding agent，从任意设备远程访问
- 团队成员共享查看或编辑 agent 会话
- 让多个 agent 通过 MCP 通道互相协作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Subshell is an open-source, self-hosted dashboard for interactive coding agents.
> L15: - **Your choice of agents.** Built-in plugins support Claude Code, Codex,
> L24: - **Let agents coordinate.** The built-in MCP server supports cross-agent

## 星数曲线

```mermaid
xychart-beta
    title "subshell-ai/subshell 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-22"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-23 23 → 2026-12-22 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c360cb099740` · [字段定义](../../DATASET.md)*
