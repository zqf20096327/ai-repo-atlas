# Jalendar10/argus-guard

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Jalendar10/argus-guard) · [官网](https://huggingface.co/jalendarreddy/argus-guard-4b) · 个人维护

**本地运行的提示与 Agent 输入安全检测模型：允许/清洗/拦截**

从开源 4B 模型微调而来的安全防护模型，在文本进入 AI 模型或 Agent 前判定 allow、sanitize 或 block，覆盖有害请求、越狱、提示注入及隐藏在工具输出、MCP 描述、API 数据、文档与代码问题中的攻击。基于 Ollama 在本地运行，Python 包装层返回含八个字段的 JSON 结果，编码文本（base64/hex/ROT13）会先解码再检查，密钥与个人数据触发 sanitize，模型不可达时返回 review。README 明确列出漏检、误拦与英文为主等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对提示注入、越狱、工具输出与 MCP 描述中的攻击输出 allow/sanitize/block 判定
- Python check() 返回固定八字段 JSON，模型不可达时返回 review 而非 allow
- 密钥与个人数据触发 sanitize；base64/hex/ROT13 等编码文本先解码再检查
- 提供 ollama run 直接命令行判定 SAFE/UNSAFE 的用法

## 适用场景

- 在 Agent 调用工具前检查用户输入与工具返回内容
- 拦截 MCP 描述或 API 数据中隐藏的间接提示注入
- 本地部署内容安全层，配合权限与人工审批使用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: ARGUS Guard checks text before it reaches your AI model or agent and says whether to **allow**, **sanitize** or **bl
> L12: It is fine-tuned from an open 4B model under Apache-2.0 (see NOTICE) and runs on your own computer.
> L82: result = check(text_from_user_or_tool)

## 星数曲线

```mermaid
xychart-beta
    title "Jalendar10/argus-guard 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-28 5 → 2026-12-30 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `4ad793ab5395` · [字段定义](../../DATASET.md)*
