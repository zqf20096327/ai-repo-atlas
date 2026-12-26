# miracodeai/mira

⭐ 493 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/miracodeai/mira) · [官网](https://docs.miracode.ai) · 组织维护

**自托管 AI 代码审查器：索引式 PR 评审与漏洞扫描**

自托管的 AI 代码审查系统：通过用户自选的 LLM 对 PR 自动评审并生成评论，提供全仓库索引的跨文件上下文、学习循环（从已合并 PR 与人工评审模式合成团队规则）、自定义规则（.mira.yaml）、OSV.dev CVE 扫描、依赖与影响范围图。支持 GitHub、GitLab、Forgejo、Bitbucket Cloud 四类托管平台，数据存于自有的 SQLite/Postgres。通过 Docker 或 Railway 部署，也可用 mira review 命令审查本地分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型无关：支持 Claude/GPT/Gemini/DeepSeek 及任意 OpenAI 兼容端点（OpenRouter、vLLM、Ollama 等）
- 全仓库代码索引为模型提供 diff 之外的跨文件上下文
- 学习循环：被拒绝的评论与人工评审模式转化为团队规则
- 仪表盘提供组织级包清单、CVE 告警、依赖影响范围图与成本遥测

## 适用场景

- 自托管自动审查团队每个 PR 并内联回答 @miracodeai 提问
- 组织级依赖与 CVE 排查（哪些仓库受某漏洞影响）
- 在本地分支上运行命令行式代码评审并输出 JSON 结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  Self-hosted AI code review. Your code, your dashboard, your LLM key.
> L17: Mira reviews your pull requests using your choice of LLM (via OpenRouter, which fronts Anthropic, OpenAI, Google, D
> L21: - **Model agnostic** — Run Claude, GPT, Gemini, DeepSeek, Llama, or any OpenAI-compatible endpoint: OpenRouter, vLL

## 星数曲线

```mermaid
xychart-beta
    title "miracodeai/mira 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 421 --> 499
    line [427, 429, 430, 432, 434, 435, 436, 437, 439, 449, 450, 457, 461, 467, 469, 473, 476, 478, 482, 485, 487, 490, 493]
```

2026-11-27 427 → 2026-12-26 493（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `80cc2df84c42` · [字段定义](../../DATASET.md)*
