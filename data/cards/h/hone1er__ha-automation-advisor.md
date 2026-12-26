# hone1er/ha-automation-advisor

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hone1er/ha-automation-advisor) · [官网](https://github.com/hone1er/ha-automation-advisor) · 个人维护

**为 Home Assistant 学习习惯并生成/修复自动化建议的 AI 集成**

一个 Home Assistant 自定义集成（HACS 可装）：读取最多 14 天设备历史，发现使用习惯后生成自动化建议，每条建议先在历史记录上回放验证，再由用户点击创建或回滚；也能修复异常自动化、按设备按键事件配置新设备。另含实验性的 live control（默认关闭、Shadow 模式起步），由决策模型控制灯光/窗帘/暖气等。本地模型（Ollama/LM Studio/vLLM/llama.cpp）或云模型均可接入；锁、警报、车库门永不触碰。仅能修改 HA 编辑器创建的自动化，且拒绝模板/蓝图等动作类型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于家庭历史数据发现习惯并生成自动化建议，先回放验证再应用
- 本地运行模型（Ollama 等）时数据不出家庭网络，含匿名化隐私模式
- Shadow 模式的实验性 live control，可将稳定行为沉淀为普通自动化
- HACS 安装支持，提供树莓派分步安装文档

## 适用场景

- 让 AI 根据家庭实际使用习惯提出自动化点子
- 自动诊断并修复行为异常的既有自动化
- 用本地模型在隐私不外泄的前提下分析家庭数据
- 实验性地让模型直接控制房间设备（Shadow 模式观察后启用）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: 1. **It writes automations for you.** Jarvis studies how your home is really used, suggests new automations, fixes
> L12: **Bring your own AI.** Use a model at home (Ollama, LM Studio, vLLM, llama.cpp), in the cloud (OpenAI, Anthropic,
> L19: - Home Assistant 2025.9 or newer. Tested on 2025.9.4 and 2026.10.4.

## 星数曲线

```mermaid
xychart-beta
    title "hone1er/ha-automation-advisor 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `40872ea98998` · [字段定义](../../DATASET.md)*
