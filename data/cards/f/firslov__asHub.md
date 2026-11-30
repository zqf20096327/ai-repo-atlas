# firslov/asHub

⭐ 139 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/firslov/asHub) · 个人维护 · 中文 README

**开源桌面 Agent 工作区：聚合会话、模型、子代理与终端**

基于 agent-sh 内核的开源桌面工作区，将对话会话、模型、子代理、PTY 终端与项目文件整合在同一界面，提供可读的执行轨迹与权限审批。支持 macOS（Apple Silicon/Intel）、Windows x64 与 Linux x64，桌面应用与浏览器视图共用同一客户端；用户以自己的 API 凭证或支持的 Codex 登录接入模型提供方。核心为 bridge 无关的 HTTP+SSE 服务器，每个会话派生并监督一个 bridge，可扩展 ACP 子进程后端。限制：Node.js 26+ 的 CLI 兼容性问题，移动端语音需兼容网关且中继非端到端加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个专家子代理：计划、探索、评审、研究、实现，模型与预算可配置
- bridge 无关架构：实现一个接口即可新增后端（ash 内核 / ACP 子进程 / PTY 终端）
- 权限提示、变更预览与会话级审批的可审查执行
- 设备互联：跨电脑或移动端 Web 应用继续授权会话

## 适用场景

- 在一个桌面工作区并行管理多会话编码任务
- 为长期运行的 Agent 任务保留可续接的历史与工具结果
- 在手机或另一台电脑上跟进本地运行的会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L10: asHub is an open-source desktop workspace powered by agent-sh. Keep conversations, models, subagents, terminals and
> L156: `src/hub.ts` is the core: a **bridge-agnostic** HTTP + SSE server that spawns and supervises one
> L170: |`AcpBridge`|a child process speaking ACP, e.g. `agent-sh-acp` or `claude-code-acp`|`--backend acp [--cmd "CMD ARG

## 星数曲线

```mermaid
xychart-beta
    title "firslov/asHub 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-10-28 139 → 2026-11-30 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7048314bd239` · [字段定义](../../DATASET.md)*
