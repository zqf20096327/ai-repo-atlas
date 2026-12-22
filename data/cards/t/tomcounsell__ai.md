# tomcounsell/ai

⭐ 33 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/tomcounsell/ai) · [官网](https://valorengels.com) · 个人维护

**AI 产品经理/工程师 agent：代办管理、决策追踪、构建交付产品**

Valor 是运行于 Yudame 的自主 AI 产品经理与工程师，拥有独立邮箱、聊天与 GitHub 账号。产品侧维护 Google Sheet 待办清单、追阻塞项、参加会议并生成纪要；工程侧在仓库内规划、实现、测试并交付变更。关键机制是模型之外一个确定性内核：按效果类别授权（read/propose/act）、按任务计量开销、以 append-only 账本记录全部操作、可即时无损停止任务。每个客户端独立 Mac 独立安装，依赖 launchd、sandbox-exec、Keychain 与 Postgres。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性内核持权：效果类别授权、消费计量、不可篡改账本、即时无损停止
- 三层架构：内核（无 LLM 参与授权）、judgement 层（托管模型做分类路由）、前沿 agent 做重活
- 效果类别三级授权：read/propose/act，向下传递不超过上限
- 以 RICE 四目标转化为系统可强制执行的四属性（Stoppable/Bounded/Legible/Correctable）

## 适用场景

- 把一个模糊目标委托给 AI 并获得可用的交付物
- 让 AI 管理产品待办、追踪决策并汇报进度
- 需要可审计、可停止的自主 agent 治理机制时参考其内核设计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: This repository is Valor himself. Each client gets its own Mac and its own install. A deterministic kernel outside 
> L111: - **Kernel.** Deterministic code that holds authority: effect classes and the broker, the ledger, stop, and steeri
> L113: - **Agents.** Frontier agents do the hard work, one `claude -p` turn at a time, each inside an effect ceiling set 

## 星数曲线

```mermaid
xychart-beta
    title "tomcounsell/ai 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 30 --> 34
    line [32, 31, 32, 33, 33]
```

2026-11-23 32 → 2026-12-22 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0860d2a06b12` · [字段定义](../../DATASET.md)*
