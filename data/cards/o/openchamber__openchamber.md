# openchamber/openchamber

⭐ 14,012 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/openchamber/openchamber) · [官网](https://openchamber.dev/) · 组织维护 · 中文 README

**AI 编码 agent 的自托管工作区：多设备接续会话**

面向使用 AI 编码 agent 的开发者，提供桌面、Web/PWA、VS Code、移动端与 CLI 多种形态的统一工作区。底层通过 OpenCode 运行 agent，也可接入本地 Claude Code CLI。关键机制包括：多个 agent 协同与 lead 调度、Session Goals 自动推进任务、Multi-run 同任务对比五个模型并 Fusion 合并结果、元素指认式 Preview 调试、GitHub issue/PR 上下文会话、QR 配对与端到端加密的远程访问，以及定时任务与会话/成本追踪。需 Node.js 24.14+ 运行 CLI/Web 形态。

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

- 多形态客户端：Desktop/Web/PWA、VS Code 扩展、iOS/Android、CLI/Server
- Multi-run 同任务最多五模型并行会话，Fusion 合并最优结果
- Session Goals 每轮检查结果并持续推进直到完成或受限于设定
- Private Relay QR 配对端到端加密远程访问，无需开放端口

## 适用场景

- 在同一工作区协调一个或多个编码 agent 完成任务
- 在手机上查看进度、回答问题、接续桌面上的会话
- 对同一任务对比多个模型产出并择优合并
- 从 GitHub issue 发起会话并把失败检查回传给 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Work with one agent or coordinate dozens. Choose your models, run on your own machines and pick up where you left
> L21: OpenChamber is open source. The desktop and web apps include OpenCode. If you already use Claude Code, connect your
> L179: OpenChamber uses OpenCode to run coding agents. We chose it because it is open source, has a solid API, and is eas

## 星数曲线

```mermaid
xychart-beta
    title "openchamber/openchamber 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13127 --> 14072
    line [13205, 13273, 13308, 13336, 13365, 13394, 13425, 13466, 13495, 13515, 13531, 13556, 13589, 13644, 13676, 13688, 13707, 13720, 13747, 13767, 13818, 13849, 13868, 13898, 13938, 13970, 13994]
```

2026-11-25 13,205 → 2026-12-24 13,994（+789）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `60bf8ec276bb` · [字段定义](../../DATASET.md)*
