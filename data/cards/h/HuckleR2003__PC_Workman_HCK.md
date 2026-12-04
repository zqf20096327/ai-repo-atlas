# HuckleR2003/PC_Workman_HCK

⭐ 76 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/HuckleR2003/PC_Workman_HCK) · [官网](https://pcworkman.dev) · 个人维护

**本地 AI 系统监控与 PC 优化助手，面向 Windows 用户**

Windows 桌面系统监控与诊断工具：实时 CPU/GPU/RAM/温度/风扇追踪、按应用的网络带宽、进程识别（373 条定义）、启动项与服务管理、清理与稳定性测试。内置 hck_GPT 离线聊天助手，基于规则意图路由（119 个训练意图、220 种回答类型），可读取本机历史记录给出解释与优化建议；可选接入本地 Ollama 处理开放式问题，不使用云 API。学习机制按工作负载建立温度基线（Welford 累积器）与电压 SPC 控制限。ZIP 免安装或源码运行，Windows 平台。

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

- 离线 AI 助手：119 意图、220 种回答类型，无 API key、无云端
- 热基线引擎按工作负载学习本机温度正常范围（Welford 在线累积）
- 电压轨 SPC 分析（Median+MAD，Nelson 规则）与主动告警
- 升级就绪评估：320 条离线硬件库匹配主板/CPU/GPU 兼容性

## 适用场景

- 用自然语言询问电脑为什么卡、某进程是否可疑
- 按游戏/待机等场景学习本机温度基线并接收异常推送
- 规划硬件升级前离线核对主板与 CPU/内存兼容性
- 管理启动项、Windows 服务与磁盘清理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L26: **220 answer types, 119 trained intents. The assistant runs 100% on your machine, no API key, no cloud LLM. Just yo
> L99: - **Hybrid Engine**: rule-based responses for known intents, an optional local Ollama model for open-ended question
> L114: - **Thermal Baseline Engine** (`core/thermal_baseline.py`): learns CPU temperature norms per workload context (idl

## 星数曲线

```mermaid
xychart-beta
    title "HuckleR2003/PC_Workman_HCK 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-12-03", "2026-12-04"]
    y-axis "stars" 73 --> 77
    line [75, 74, 75, 76, 76]
```

2026-11-01 75 → 2026-12-04 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `841d7969ec83` · [字段定义](../../DATASET.md)*
