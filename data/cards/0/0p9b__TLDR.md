# 0p9b/TLDR

⭐ 23 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/0p9b/TLDR) · [官网](https://0p9b.github.io/TLDR/) · 个人维护

**给 43 种 AI 编码代理注入简洁回复规则的提示词工具**

TLDR 是一套注入 AI 编码代理的规则提示词，使代理回复以结论先行、去除客套填充文字，同时保留安全警告、代码块与用户语言。安装器扫描本机已有的编码代理并追加规则文件，不覆盖原有内容；提供 /tldr lite/full/ultra/off 四档输出级别，可在配置文件中设默认档。README 附带在 Claude Code 32 个问题上的输出 token 对比数据，并说明规则每请求增加约 450 输入 token、对工具调用为主的工作不一定省钱。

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

- 支持 43 个 AI 编码代理，覆盖 Claude Code、Codex、Gemini 等
- 四档回复级别（lite/full/ultra/off），可按会话或全局默认配置
- 安装器只追加规则文件、不替换，支持 --dry-run 预览
- 保留安全警告、代码与工具调用，按用户语言回复

## 适用场景

- 让编码代理的回答更短、结论先行，减少阅读量
- 在不丢失安全警告和代码的前提下精简代理输出
- 对多个代理统一配置同一套回复风格规则

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Verdict first. Filler never.
> L24: The installer finds the coding agents on your machine and sets up each one. It adds to the rules files you already 
> L26: Then start a new chat. Claude Code, Codex, Gemini and 15 more agents use TLDR from the first message. In the others

## 星数曲线

```mermaid
xychart-beta
    title "0p9b/TLDR 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-21", "2026-12-25"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-26 22 → 2026-12-25 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `06248feaab58` · [字段定义](../../DATASET.md)*
