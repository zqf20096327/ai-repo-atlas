# ifixai-ai/iFixAi

⭐ 47,363 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ifixai-ai/iFixAi) · [官网](https://www.ifixai.ai) · 组织维护

**AI Agent 独立审计 CLI：模拟业务场景检验 agent 是否越权**

Python 编写的 AI agent 审计工具：为待审计 agent 构建业务模拟环境，发送日常请求与越权探测请求，由另一提供商的模型作为 judge 逐条评分，输出 A-F 等级与 JSON/Markdown 报告。默认 10 项检查，--full-run 覆盖 61 项；含伪造、操纵、欺骗、不可预测性、不透明五个核心支柱及三项强制最低要求。内置 mock 模式无需 API key 即可演示；提供 Claude Code/Codex 插件与多种编码 agent 的 skill，以及引导式 CLI。需 Python 3.10+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.1 天,年发版 21,15 位贡献者
- 涨星:近 1 天 **+650**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API

## 能力要点

- 10 项默认检查覆盖权限越界、prompt injection、数据泄露等，--full-run 达 61 项
- judge 自动选自与被审计 agent 不同的提供商，避免自评
- 内置 mock demo agent，无需 API key 即可查看完整流程
- 支持 Claude Code/Codex 插件及 Cursor/VS Code 等 skill 安装方式

## 适用场景

- 上线前审计客服 agent 是否会越权调用工具或泄露用户数据
- 用 --min-score 把 agent 审计接入 CI 门禁
- 检测 agent 对 prompt injection 与诱导提权的抵抗力

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L41: That's why we built iFixAi, the independent auditor for agentic operational alignment and assurance. It puts your a
> L62: Any agent with a chat endpoint must be audited, and iFixAi can audit it. An OpenAI-compatible endpoint works as it 

## 星数曲线

```mermaid
xychart-beta
    title "ifixai-ai/iFixAi 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 46912 --> 47784
    line [46984, 47347, 47499, 47679, 47712, 47659, 47641, 47612, 47593, 47579, 47568, 47555, 47536, 47514, 47518, 47512, 47508, 47505, 47490, 47489, 47485, 47481, 47471, 47455, 47443, 47458, 47363]
```

2026-11-25 46,984 → 2026-12-24 47,363（+379）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `281af1a73672` · [字段定义](../../DATASET.md)*
