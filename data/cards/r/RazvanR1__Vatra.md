# RazvanR1/Vatra

⭐ 41 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RazvanR1/Vatra) · [官网](https://razvanr1.github.io/Vatra/) · 个人维护

**Home Assistant 本地大脑：学习习惯、发现异常、语音 Jarvis**

以 Home Assistant add-on 形式运行的家庭自动化辅助组件：从人的行为中挖掘时间型与序列型习惯并在历史数据上回测，经用户批准后生成原生 HA 自动化；按小时基线检测异常状态、清理失效设备、提供设备用电成本统计与周报。习惯与基线学习不依赖 AI；可选接入本地 Ollama 或 OpenAI 兼容服务器驱动领域 Agent 与 Jarvis 对话/语音，所有设备操作经审批与安全护栏。支持 5 种语言，数据存于本地 SQLite。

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

- 习惯挖掘 + 历史回测，批准后生成可编辑、可撤销的原生 HA 自动化
- 按小时基线的异常检测，无需设备清单或阈值配置
- 锁/警报/阀门等重要设备强制审批，Shell 与 Supervisor 调用被阻断
- 通过 HA Assist 实现语音对话（手机/手表/语音卫星）

## 适用场景

- 让家庭自动化从日常习惯中自动生成并逐条审批
- 接收异常状态、设备掉线、电池低电量的分组提醒
- 通过语音向家里问话或下达经安全护栏的指令
- 清理长期无数据的僵尸设备实体

## 场景标签

`工作流自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L14: **Vatra** (Romanian for *hearth* – the heart of the home) **is a local brain for your home.** It watches what happe
> L17: Everything runs on your hardware. The AI part (Ollama) is optional and only used when it adds value.
> L33: |🤖 **Local AI agents** (optional)|Climate, Energy, Security and Server/homelab agents analyse the house every few h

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `cdd8e950abd9` · [字段定义](../../DATASET.md)*
