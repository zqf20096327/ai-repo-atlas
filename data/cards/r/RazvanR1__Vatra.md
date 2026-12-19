# RazvanR1/Vatra

⭐ 41 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RazvanR1/Vatra) · [官网](https://razvanr1.github.io/Vatra/) · 个人维护

**Home Assistant 本地附加组件：学习居家习惯、发现异常、语音对话**

以 Home Assistant add-on 形式运行的本地家庭自动化大脑：从人的操作（而非已有自动化）中挖掘时间型与序列型习惯，先在历史数据上回测再提议生成原生 HA 自动化（可撤销）；按小时基线检测异常状态；提供审批通知、守卫（失联设备/低电量）、度假模式、周报、死设备清理与电费核算。核心学习与检测不依赖 AI；AI agents 与 Jarvis 对话为可选功能，通过 Ollama 或任意 OpenAI 兼容服务器接入，默认仅产出观察结果，涉及设备的操作必须经审批，并设有不可绕过的安全栏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 习惯挖掘先在历史数据回测，批准后生成可读可撤销的原生 HA 自动化
- 无需设备清单或阈值，按小时基线自动检测异常（静默传感器、频繁翻转、门窗久开等）
- 可选本地 AI agents（气候/能源/安全/服务器）与 Jarvis 语音对话，经 Assist 集成
- 锁/报警/阀门等重要设备强制审批，Shell 命令与 Supervisor 调用被直接阻断

## 适用场景

- 让家庭自动化从我的日常作息中自动生成并逐条审批
- 在本地检测家中传感器异常和失联设备
- 通过语音向家里的管家提问或下达指令
- 统计各设备在账单周期内的真实电费/燃气费

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L15: Everything runs on your hardware. The AI part (Ollama) is optional and only used when it adds value.
> L69: - Home Assistant **OS** or **Supervised** (it is an add-on / app).
> L73:  (tested with `qwen3.5:9b` on a 12 GB GPU). Without it, everything except the agents and Jarvis still works.

## 星数曲线

```mermaid
xychart-beta
    title "RazvanR1/Vatra 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 42
    line [36, 37, 39, 40, 39, 38, 39, 41, 41]
```

2026-11-20 36 → 2026-12-19 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `89d6bfaf77d4` · [字段定义](../../DATASET.md)*
