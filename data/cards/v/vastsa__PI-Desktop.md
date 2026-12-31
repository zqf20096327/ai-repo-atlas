# vastsa/PI-Desktop

⭐ 8,824 · TypeScript · LGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/vastsa/PI-Desktop) · [官网](https://www.aiuo.net) · 组织维护 · 中文 README

**给开发者的本地优先 AI agent 桌面工作区，可插件化扩展**

基于 Electron + Rust 核心的桌面应用，为 AI agent 提供独立于 IDE/终端的持久工作区：项目管理、可跨启动延续的 Session、diff 审查、命令输出检查与权限层。内置 Agent/PTC/Plan/Goal 四种模式，支持 Subagent 委派与多 Worker Session 并行编排。模型可替换（云模型/本地模型/自定义网关），插件以 .piplug 包或市场分发，可注册工具、面板、MCP 服务等。项目/会话/日志默认本地存储，提供 macOS/Windows/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种内置模式：Agent、PTC 批量工具调用、Plan 先审后行、Goal 目标驱动
- Subagent 与 Session Orchestrator 两级委派，Worker Session 独立上下文可检视
- 插件系统：命令/面板/悬浮部件/Agent 工具/MCP 服务/消息总线
- LAN WebUI 与 HTTPS 反代公网访问，支持从手机继续会话

## 适用场景

- 把编码 agent 从终端/IDE 迁到独立桌面环境统一管理项目与会话
- 并行编排多个 agent 分工完成实现、测试分析、代码审查
- 通过本地模型在私有代码任务中使用 agent
- 在手机浏览器上查看和继续桌面上的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ### A modular desktop workspace for AI agents
> L36: > **Give AI agents a persistent, independent, and extensible desktop workspace of their own.**
> L153: Read code, edit files, run commands, test, and iterate.

## 星数曲线

```mermaid
xychart-beta
    title "vastsa/PI-Desktop 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 8295 --> 8872
    line [8343, 8370, 8387, 8409, 8431, 8446, 8457, 8473, 8513, 8534, 8550, 8559, 8565, 8583, 8593, 8618, 8632, 8646, 8658, 8673, 8692, 8720, 8730, 8741, 8761, 8774, 8824]
```

2026-12-01 8,343 → 2026-12-31 8,824（+481）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `613b85c9640e` · [字段定义](../../DATASET.md)*
