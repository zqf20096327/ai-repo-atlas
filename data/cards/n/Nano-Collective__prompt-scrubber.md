# Nano-Collective/prompt-scrubber

⭐ 26 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Nano-Collective/prompt-scrubber)

**本地清洗提示词中敏感信息的 CLI/代理工具**

本地运行的 Node.js 工具：在提示词发送到云端 LLM 之前，用本地检测器把邮箱、密钥、路径、电话、地址、信用卡号、IP 等标识性内容替换为稳定占位符，并提供 inspect（检测实体与置信度）、diff（前后对比）、--min-confidence 阈值过滤；响应返回后在本地经会话文件还原（rehydrate）为原值。提供 CLI 与 Node.js API，支持剪贴板监听、透明代理模式、会话文件加密与 TTL 自动清理。README 明确声明它只做内容层部分防护，不提供匿名性，检测器可能漏检。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地映射敏感内容为占位符并支持本地还原响应
- inspect/diff/--min-confidence 提供发送前审查机制
- 透明代理模式：SDK 指向本地代理转发上游 API
- 会话文件加密与 TTL 垃圾回收

## 适用场景

- 向云端 LLM 提问前清除邮件、密钥、路径等标识内容
- 通过本地代理拦截并清洗发往上游 API 的请求
- 在本地安全还原模型响应中的占位符

## 场景标签

 · 领域:LLM 基础设施/隐私工具

## 证据(README 行号)

> L5: `prompt-scrub` is a local-first utility designed to strip identifying content out of prompts and messages before the
> L16: It maps sensitive data (emails, secrets, paths, URLs, phone numbers, postal addresses, credit cards, IBANs, SSNs, I
> L130: **CLI: Run a transparent scrubbing proxy**

## 星数曲线

```mermaid
xychart-beta
    title "Nano-Collective/prompt-scrubber 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1c0a3beb60be` · [字段定义](../../DATASET.md)*
