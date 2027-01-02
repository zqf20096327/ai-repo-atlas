# flare-collection/flare-redact

⭐ 57 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 组织维护

**从日志、LLM 提示与提交中脱敏密钥与 PII 的多语言库**

本地运行的脱敏库，提供 157 个检测器与 24 种语言的密钥/证件词表，不仅匹配字段名还检测字段值。占位符可还原：模型或第三方看到掩码文本，应用侧拿回真实值，支持流式。提供 OpenAI/Anthropic 客户端包装、Claude Code/Codex 网关、pino/winston、Sentry、pre-commit/GitHub Actions 等集成路径；JS/Python/Go 核心零依赖，六语言引擎共用同一检测器规范与一致性测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 157 个检测器（103 个默认开启），带校验和验证，24 种语言词表
- 占位符可还原，模型/供应商只见掩码，应用取回真实值
- 本地进程内运行，无模型调用、无网络请求，JS/Python/Go 零依赖
- 六语言引擎运行同一检测器规范并通过同一一致性测试套件

## 适用场景

- 调用 OpenAI/Anthropic 前把客户 PII 变成占位符再还原回复
- 日志与 Sentry 事件离开进程前掩码令牌、卡号与邮箱
- pre-commit/CI 中扫描并标注新增行中的密钥
- 通过网关让 Claude Code/Codex 读写文件时不外泄密钥

## 场景标签

 · 领域:安全/隐私（数据脱敏）

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L117: |**LLM calls**|OpenAI Anthropic Vercel AI SDK LangChain MCP|
> L190: npx flare-redact gateway --upstream https://api.anthropic.com

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-04 56 → 2027-01-02 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3c00a81f94b5` · [字段定义](../../DATASET.md)*
