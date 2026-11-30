# harryopo/tdsf-terminal-agent

⭐ 91 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/harryopo/tdsf-terminal-agent) · [官网](https://harryopo.github.io/tdsf-terminal-agent/) · 个人维护 · 中文 README

**面向 Linux 运维的桌面 AI 终端工作台，Agent 在真实 shell 中可审计执行**

Tauri 桌面应用，集成本地 PTY、WSL、SSH/SFTP 会话、编辑器与文件树，内嵌接进执行链路的运维 Agent：命令逐字符写入可见终端并回流输出，按 L0–L4 影响分级、黑名单硬拦截与人工审批卡控制写操作。Agent 运行时为 Python sidecar + Strands Agents，注册 25 个工具；本地知识检索用 SQLite FTS5 + sqlite-vec + RRF，全程在本机完成，模型推理由用户配置的服务承担。当前仅发布 Windows x64 预稳定版安装包，且部分修复尚未打进安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 命令写入可见 PTY/SSH 终端，真实回显与退出码如实上报
- 命令影响分级、灾难性操作硬拦截、人工审批卡与熔断机制
- 25 个注册工具覆盖运维动作、远程文件、知识与技能
- 本地知识检索：FTS5 关键词 + sqlite-vec 向量 + RRF 融合，不外发

## 适用场景

- 在可视审批下让 Agent 代为执行 Linux 服务器巡检与排障
- 通过 SSH 管理多台服务器、SFTP 编辑文件与端口转发
- 用教学档逐步学习 Linux 运维命令的真实执行过程
- 本地文档知识库检索辅助运维问答

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L41: TDSF Terminal Agent 是一款桌面终端工作台：本地 PTY、WSL、SSH 会话、编辑器、文件树，加上一个**接进执行链路的 AI 运维 Agent** —— 不是"终端旁边挂一个聊天框"。
> L54: - 单一 `main` Agent，由 Strands Agents 驱动；**工具注册表是实现、Schema 与策略的唯一真源**，模型看到的参数与代码接收的参数由门禁钉住一致。
> L144: |Agent 运行时|Python sidecar + Strands Agents（DeepSeek / 智谱 / 通义 / Kimi / 豆包 / Ollama / 自定义 OpenAI 兼容端点）|

## 星数曲线

```mermaid
xychart-beta
    title "harryopo/tdsf-terminal-agent 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-21", "2026-11-27", "2026-11-30"]
    y-axis "stars" 90 --> 93
    line [91, 92, 91, 91]
```

2026-10-28 91 → 2026-11-30 91（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `c1513e76a2f7` · [字段定义](../../DATASET.md)*
