# glincker/glin-profanity

⭐ 70 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/glincker/glin-profanity) · [官网](https://www.glincker.com/tools/glin-profanity) · 组织维护

**离线运行的脏话/PII/密文检测库，含 MCP server 与多语言词典**

提供文本内容审核功能的库：默认基于词典与混淆规则检测脏话（分隔符、掩码、拉伸字母、HTML 实体、leetspeak、Unicode 同形字），可选启用 TensorFlow.js 毒性模型；另提供规则式 prompt injection（50 模式）、密钥泄露（110 模式）与 PII 扫描/脱敏。支持 24 种语言词典，提供 npm 与 PyPI 双语言包、React hook、LRU 结果缓存，并通过 24 个 MCP 工具供 Claude Desktop/Cursor/Windsurf 调用。核心包约 12 KB，完全离线运行。README 附带自建基准与已知误报/漏报清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词典+规则检测 leetspeak、Unicode 同形字、HTML 实体等混淆手法，默认开启 standard 级别
- 可选 TensorFlow.js 毒性检测模型（opt-in）
- 24 个 MCP 工具接入 Claude Desktop/Cursor/Windsurf，含 PII 脱敏与密钥扫描
- npm/PyPI 双语言包，12 KB 核心包，完全离线运行

## 适用场景

- 聊天平台实时过滤消息中的脏话
- 游戏玩家名与聊天中检测混淆脏话
- LLM 管道入日志前扫描 PII 与 API 密钥
- 让 AI 助手通过 MCP 调用内容审核工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L33: |glin-profanity|npm|Core profanity filter for JavaScript/TypeScript|
> L42: Glin Profanity is the **MIT-licensed, Node-native, MCP-first** answer. It runs entirely offline, ships a 12 KB core
> L98: |ML toxicity detection|Yes (TensorFlow.js, opt-in)|No|Yes (PyTorch)|Yes (Llama)|Yes (transformers)|

## 星数曲线

```mermaid
xychart-beta
    title "glincker/glin-profanity 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-20", "2026-12-01"]
    y-axis "stars" 65 --> 71
    line [66, 67, 66, 69, 70, 70]
```

2026-10-29 66 → 2026-12-01 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `957b850a4102` · [字段定义](../../DATASET.md)*
