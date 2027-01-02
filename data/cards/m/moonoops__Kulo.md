# moonoops/Kulo

⭐ 7 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/moonoops/Kulo) · [官网](https://kulo.dev) · 个人维护 · 中文 README

**自托管跨设备个人多智能体中枢：一处对话，多机执行**

将电脑、手机与本地编码 CLI 上的 AI 工具统一到一个常驻主脑（Hub）之下，用户从任意设备与同一个持续助手对话；复杂任务并行分派给 6 类内置角色与 10+ 外部 ACP agent。Hub 集中运行 agent 循环并持有 SQLite 状态，执行环境（Env）按需挂载、出站连接无需公网 IP；内置公私双库内存隔离、Seatbelt/Bubblewrap 沙箱、三条红线确认机制与主备 Hub 故障转移。macOS/Linux 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1-to-1-to-N 模型：单一主脑并行编排多 worker，含 6 类内置角色
- 前沿模型规划+本地小模型（oMLX/Ollama）后台值守通知分诊与摘要
- SQLite 双库内存：私有库 worker 与外部 agent 不可访问
- OS 沙箱、隔离工作副本、staged diff 审核与 kulo-rescue 回滚

## 适用场景

- 在手机、手表、桌面间与同一个常驻助手连续对话
- 复用已有的 Gemini/ChatGPT/Claude 订阅作为 worker 或主脑
- 让长任务在合盖笔记本之外的其他机器上继续运行
- Android 设备作为受控执行环境做屏幕/应用/文件自动化

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L26: **Kulo** unifies AI tools across your computers, mobile devices, and local coding CLIs under a single always-on bra
> L32: - **Hub & Execution Split**: The agent loop runs centrally on the Primary Hub (`@kulo/hub`), which owns SQLite conv
> L42: - **1-to-1-to-N Model**: One user (**1**) connects across desktop, mobile, voice, or alerts to a single persistent 

## 星数曲线

```mermaid
xychart-beta
    title "moonoops/Kulo 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-21 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f23f8b9c6f88` · [字段定义](../../DATASET.md)*
