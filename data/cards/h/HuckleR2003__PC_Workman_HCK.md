# HuckleR2003/PC_Workman_HCK

⭐ 77 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/HuckleR2003/PC_Workman_HCK) · [官网](https://pcworkman.dev) · 个人维护

**学习本机常态的 Windows 系统监控器，附离线问答助手**

面向 Windows 用户的系统监控与诊断工具：实时跟踪 CPU/GPU/RAM、温度、每应用网络带宽与历史日志；通过 Welford 在线统计学习本机各负载下的温度基线，用 SPC 方法分析电压轨异常；内置离线助手 hck_GPT，244 种回答类型、英/波双语、规则引擎加可选本地 Ollama 模型，无需 API key 与云端 LLM。通过 Microsoft Store 或 ZIP 发布，Sigstore 签名，GPL-3.0，由个人在公开构建方式下开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hck_GPT 离线助手：244 种回答类型、119 个训练意图，100% 本机运行
- Thermal Baseline Engine 用 Welford 在线累加器学习各负载温度基线
- Voltage Rail Analyzer 对 12V/5V/3.3V 轨做 SPC（Median+MAD、Nelson 规则）
- 471 条离线硬件库支持升级兼容性判定（CPU/主板/内存搭配）

## 适用场景

- 用自然语言询问'为什么我的电脑现在很慢'并获得解释
- 检查陌生进程是否可疑（如 cs2.exe 身份核验）
- 规划硬件升级前判断 CPU/主板/内存是否兼容
- 按游戏负载学习本机正常温度范围并主动推送异常告警

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L24: Most monitoring tools give you numbers. PC Workman gives you **answers**.
> L30: **244 answer types, 119 trained intents. The assistant runs 100% on your machine, no API key, no cloud LLM. Just yo
> L112: - **Hybrid Engine**: rule-based responses for known intents, an optional local Ollama model for open-ended questio

## 星数曲线

```mermaid
xychart-beta
    title "HuckleR2003/PC_Workman_HCK 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-16", "2026-12-17"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-11-18 75 → 2026-12-17 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `5bcebe2b0748` · [字段定义](../../DATASET.md)*
