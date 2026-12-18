# myrialabs/clopen

⭐ 68 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/myrialabs/clopen) · [官网](https://clopen.myrialabs.dev) · 组织维护

**AI 编码代理的一体化工作区：多引擎聊天/终端/git/远程访问**

面向使用 AI 编码代理的开发者的本地 Web 工作区：在一个界面里聚合多引擎聊天（Claude Code、Codex、Cursor 等按需安装）、多账号切换、xterm.js 终端、git 管理、浏览器预览、数据库客户端与移动端远程访问。提供类 git 的会话检查点回滚、AES-256-GCM 加密的第三方凭据集成、MCP 连接器同步、Skills/Subagents 跨引擎共享。依赖 Bun.js 运行，AI 引擎不打包随附，需从 Stack 面板按需安装并登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎/多账号按会话切换，引擎按需安装于 ~/.clopen 隔离目录
- 类 git 多分支检查点，回滚 AI 对话而不动真实 git 历史
- 集成 MCP registry、OAuth 连接与每引擎工具暴露控制
- 手机/平板扫码远程访问，聊天/终端/预览跨设备实时同步

## 适用场景

- 在同一界面切换多个 AI 编码代理引擎和账号写代码
- 从手机或平板远程查看和继续本机上的 AI 编码会话
- 回滚 AI 修改到对话中的某个检查点而不动 git 历史
- 本地开发服务器通过公网 HTTPS 链接分享给他人访问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  All-in-one workspace for AI coding agents
> L19: All-in-one workspace for AI coding agents — Claude Code, OpenCode, Codex, Copilot, Qwen Code, Pi, Cline, and Cursor
> L45: - **Multi-Engine Support** — Switch between Claude Code, OpenCode, Codex, GitHub Copilot, Qwen Code, Pi, Cline, and

## 星数曲线

```mermaid
xychart-beta
    title "myrialabs/clopen 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-19 65 → 2026-12-18 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c8a9dfe795fa` · [字段定义](../../DATASET.md)*
