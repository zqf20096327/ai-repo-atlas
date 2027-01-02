# cyqlelabs/factor

⭐ 14 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cyqlelabs/factor) · [官网](https://fctr.app) · 组织维护

**驻留本机、可接电话的持久记忆 AI agent（Go 单二进制）**

用 Go 编写的单文件静态二进制 AI agent：同一 agent 可通过终端、Telegram、电话语音或本机语音交互，共享工具与长期记忆（smrti，做记忆整合与衰减而非日志式存储）。支持驱动真实浏览器（CDP/防指纹 Firefox）、操作桌面（键鼠/截图/剪贴板，X11/Wayland/macOS/Windows）、后台长任务与来电/短信通知；多机可通过 A2A 加密配对协作。提供本地 322M 决策模型 Laya 做 typed decisions，含费用计量、prompt 前缀缓存、provider 故障转移与安全约束。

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

- 单静态 Go 二进制，多渠道（终端/Telegram/电话/语音）同一 agent 与记忆
- smrti 记忆引擎：显著性排序召回、整合衰减、remember/recall/forget/reflect 工具
- OpenAI 兼容与原生 Anthropic 的 provider 故障转移，按会话计量与限额
- 本地 onnxruntime 上的 322M Laya 决策模型，支持 browser_run 单调用页内操作

## 适用场景

- 让 agent 替我接听电话并转达结果
- 在桌面和浏览器上执行网页与系统操作任务
- 多台机器组成协作组，互相委派任务
- 本地离线语音/记忆方案，控制 API 花费

## 场景标签

`AI 助手` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: **A fast, lightweight AI agent that lives on your machine — with hands on your
> L31: |🧠 **Memory as the soul**|Salience-ranked recall every turn, consolidation that decays and prunes, plus `remember` 
> L35: |🔁 **Provider failover**|OpenAI-compatible (OpenRouter, Ollama, LM Studio, Groq, llama.cpp, …) and native Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "cyqlelabs/factor 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 17
    line [16, 13, 12, 13, 14, 14]
```

2026-12-04 16 → 2027-01-02 14（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8ddb8b6493f1` · [字段定义](../../DATASET.md)*
