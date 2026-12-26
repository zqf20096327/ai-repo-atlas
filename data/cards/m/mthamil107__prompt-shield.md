# mthamil107/prompt-shield

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/mthamil107/prompt-shield) · [官网](https://mthamil107.github.io/prompt-shield/) · 个人维护

**为 LLM 应用拦截提示注入攻击的开源检测层**

以 Python 库形式提供的提示注入检测层，定位为纵深防御体系中的一层而非保证。包含 35 个输入检测器（覆盖 10 种语言、7 种编码、Smith-Waterman 序列比对、多轮话题漂移等）、9 个输出扫描器（毒性、代码注入、PII、幻觉等）、DeBERTa 语义分类器与多编码预处理管线；v0.6.0 起提供 ed25519 签名的联邦威胁情报源，v0.7.0 起提供 ToolResultGuard 处理工具结果注入。支持 OpenAI/Anthropic 客户端包装器、GitHub Action、Docker REST API 与多框架集成，声明 1844 个测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个输入检测器与 9 个输出扫描器，覆盖 10 种语言与多类编码混淆
- ed25519 签名的联邦威胁情报源（CC0 数据，离线签名）
- ToolResultGuard：针对工具结果间接注入的扫描+分类+执行管线
- 提供 MCP server、GitHub Action、Docker REST API 与 Prometheus 指标

## 适用场景

- 为我的 agent 应用在用户输入与工具返回内容处拦截提示注入
- 在 CI 中扫描 PR 中的注入与 PII 内容
- 给 LLM 应用加输出侧的 PII/越狱/幻觉检测
- 接入 LangChain/CrewAI 等框架作为防护回调

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: An open-source prompt-injection detection layer for LLM applications — one layer of a defense-in-depth setup, not a
> L194: |**OpenAI / Anthropic**|Drop-in client wrappers (block or monitor mode)|

## 星数曲线

```mermaid
xychart-beta
    title "mthamil107/prompt-shield 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 26
    line [20, 21, 22, 23, 24, 25, 25]
```

2026-11-27 20 → 2026-12-26 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5fa2081ffa09` · [字段定义](../../DATASET.md)*
