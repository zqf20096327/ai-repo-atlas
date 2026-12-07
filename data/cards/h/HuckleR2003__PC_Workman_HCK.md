# HuckleR2003/PC_Workman_HCK

⭐ 76 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/HuckleR2003/PC_Workman_HCK) · [官网](https://pcworkman.dev) · 个人维护

**面向 PC 用户的本地离线 AI 系统监控与诊断工具**

Windows 桌面系统监控应用：实时跟踪 CPU/GPU/RAM、温度、网络与进程，并内置本地聊天助手 hck_GPT，用自然语言回答诊断与优化问题。助手采用规则引擎（245 种回答类型、119 训练意图）加可选本地 Ollama 模型的混合方案，无需 API key 或云端 LLM。通过 Welford 在线统计学习本机各负载下的温度基线，对电压轨做 SPC 异常检测，维护 373 条进程知识库与离线硬件兼容库。提供 Microsoft Store 安装包、ZIP 免安装包与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地混合引擎：规则意图匹配 + 可选 Ollama 本地模型，无 API key、无云端
- 按工作负载学习的温度基线（Welford 在线累积器）与电压轨 SPC 检测（Median+MAD、Nelson Rules）
- 离线硬件兼容库（174 CPU/79 GPU/58 芯片组）与升级建议
- 波/英双语自动检测，学习中心展示本机习得数据

## 适用场景

- 用自然语言询问电脑为什么变慢、某进程是否可疑
- 按本机历史判断温度/电压是否异常
- 装机前离线核对 CPU/主板/内存兼容性
- 管理开机自启动项与驱动健康检查

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L26: **245 answer types, 119 trained intents. The assistant runs 100% on your machine, no API key, no cloud LLM. Just yo
> L99: - **Hybrid Engine**: rule-based responses for known intents, an optional local Ollama model for open-ended question

## 星数曲线

```mermaid
xychart-beta
    title "HuckleR2003/PC_Workman_HCK 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-03", "2026-12-07"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 76]
```

2026-11-07 74 → 2026-12-07 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `33155e98a437` · [字段定义](../../DATASET.md)*
