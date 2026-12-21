# nodecode-ai/nodecode

⭐ 335 · Common Lisp · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nodecode-ai/nodecode) · [官网](https://nodecode.ai) · 组织维护

**Lisp 编程环境中的自改写编码 agent，运行于 SBCL 单进程**

Nodecode 是运行在 SBCL 上的常驻 agent：模型唯一的工具是在运行中的程序里求值 Lisp，定义即时生效并以 git 提交保存，因此它能自己写工具、改自身行为并带代际回滚。更新无需重启，逐个定义热替换；功能以 cell（文件夹单元）形式组织，自带 Discord/Telegram/Slack 机器人、浏览器、手机等客户端，全部连到同一本地网关。支持四种模型接入方言，数据存于 ~/.nodecode/。README 明确说明不带沙箱，eval 以当前用户全部权限运行，建议放容器/VM 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型唯一工具为 eval：在运行中的 SBCL 进程里求值并保留 Lisp 定义
- 热更新与代际管理：nodecode generations / rollback N，无需重启
- cell 机制：机器人、MCP、cron、多会话协作、PR 评审等可插拔单元
- 本地网关统一终端/浏览器/手机/机器人多客户端

## 适用场景

- 让 agent 在终端里自己编写缺失的工具并长期保留
- 通过 Discord/Telegram 机器人远程调用同一个 agent
- 多会话在共享文件夹中协作完成一个任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Nodecode is an agent that rewrites itself. It runs as one process in SBCL, a Common Lisp system, and shells attach 
> L118: Any provider that speaks one of four wire dialects: `openai-completions`, `openai-responses`, `anthropic` or `goog
> L126: Nodecode ships no sandbox. `eval` runs Lisp and shell commands with everything your user account can do. The `guar

## 星数曲线

```mermaid
xychart-beta
    title "nodecode-ai/nodecode 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 279 --> 340
    line [284, 286, 287, 288, 289, 290, 292, 293, 295, 296, 297, 299, 300, 301, 305, 307, 308, 310, 316, 330, 332, 334, 335]
```

2026-11-22 284 → 2026-12-21 335（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `04a3fb8b2fbe` · [字段定义](../../DATASET.md)*
