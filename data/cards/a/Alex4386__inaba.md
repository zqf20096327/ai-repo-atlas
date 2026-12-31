# Alex4386/inaba

⭐ 7 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Alex4386/inaba) · [官网](https://inaba.alex4386.me) · 个人维护

**自托管远程编码代理平台：在自有机器上运行 agent 并从浏览器驱动**

inaba（因幡）让开发者在自己机器上运行编码 agent，并通过浏览器（含手机）远程驱动：server 二进制提供 Web UI、账号与中继，host 二进制在各开发机上运行 agent 与终端。支持线程对话、按回合 diff、worktree、PR 操作、消息排队、线程跨主机迁移与中途切换 agent；提供 OIDC/密码/Passkey/2FA 认证、无遥测、REST/Connect API 与流式事件。Agent 经 ACP 协议接入，Claude Code、Gemini CLI 等可用；不支持 ACP 的以普通终端方式运行。主机向外连接服务器，NAT/CGNAT 环境无需开端口。作者标注项目处于早期、变动快。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双二进制架构：server 对外提供 UI/API，host 在开发机运行 agent，主机主动外连免开端口
- 线程管理：rewind、fork、队列、跨主机迁移与中途切换 agent
- 经 ACP 协议接入 Claude Code、Gemini CLI 等 agent，不兼容的按普通终端运行
- 全部 REST/Connect API，事件流经 JSON lines 或 SSE 输出

## 适用场景

- 在台式机启动编码任务后从手机继续跟进
- 团队多人协作时互相接手彼此的 agent 线程
- 在 NAT/CGNAT 环境下远程访问家中开发机上的 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: <code>inaba</code> (因幡) is a remote coding thing tailored for developers in "bunny speed".
> L6: It runs coding agents on **your own** machines and lets you drive them from whatever browser you have around. Start 
> L32: Agents talk over ACP, so Claude Code, Gemini CLI and friends work. If yours doesn't speak it, run it as a plain ter

## 星数曲线

```mermaid
xychart-beta
    title "Alex4386/inaba 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-12 3 → 2026-12-31 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3fb709501e19` · [字段定义](../../DATASET.md)*
