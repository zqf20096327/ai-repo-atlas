# nodecode-ai/nodecode

⭐ 344 · Common Lisp · MIT · 推送 2026-12-29 · [GitHub](https://github.com/nodecode-ai/nodecode) · [官网](https://nodecode.ai) · 组织维护

**用 Common Lisp 编写、可自我改写的终端编程 agent**

以单个 SBCL 进程运行的编程 agent，模型唯一工具是在运行中的程序里求值 Lisp 表达式：定义即写即用并按文件保存、用 git 提交，每次启动加载。通过 cell 机制扩展能力（浏览器、Discord/Telegram/Slack 机器人、cron、多会话协作、MCP、网页搜索等），支持网关让终端、浏览器、手机、RPC 客户端共用同一实例。支持热更新与代际回滚。README 明确说明不带沙箱，eval 以用户全部权限执行，建议在容器或 VM 中运行。MIT 许可，运行依赖用户自备的 provider key。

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

- 模型通过 eval 工具在运行中的 SBCL 进程里定义并持久化 Lisp 代码
- cell 机制：discord/telegram/slack/web/cron/team/mcp 等 16 个内置单元，nc:// 安装
- 运行中逐定义热更新，支持 nodecode generations 与 rollback 回滚
- 网关架构：终端、浏览器、手机、RPC 共连同一进程

## 适用场景

- 在终端里让 agent 读写代码并自行补写缺失的工具
- 通过 Discord/Telegram 机器人与手机远程接入同一个 agent
- 多个会话在共享文件夹协作完成一个任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Nodecode is an agent that rewrites itself. It runs as one process in SBCL, a Common Lisp system, and shells attach 
> L61: *"Its programs are in the same format as its data."* (John McCarthy, 1984). Code is data, so a program can rewrite 

## 星数曲线

```mermaid
xychart-beta
    title "nodecode-ai/nodecode 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 287 --> 349
    line [292, 293, 295, 296, 297, 299, 300, 301, 305, 307, 308, 310, 316, 330, 332, 334, 335, 336, 338, 339, 340, 341, 344]
```

2026-12-01 292 → 2026-12-30 344（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bdf228de48a4` · [字段定义](../../DATASET.md)*
