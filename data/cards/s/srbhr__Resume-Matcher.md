# srbhr/Resume-Matcher

⭐ 29,806 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/srbhr/Resume-Matcher) · [官网](https://resumematcher.fyi/) · 个人维护

**本地自托管的 AI 简历定制工具：按职位描述改写简历**

开源简历构建工具：用户上传母版简历（PDF/DOCX）并粘贴职位描述，系统生成针对该职位的定制简历、求职信（200-300 词默认结构）与面试准备内容，输出可被 ATS 解析的 PDF。架构为 FastAPI 后端 + Next.js 前端 + SQLite（可选 PostgreSQL），通过 LiteLLM 接入 100+ 模型，支持 API key 云端模型或 Ollama 本地模型，也可经 MCP 由 Claude Code/Cursor 等编码代理驱动而无需自带 API key。ATS 评分与解析检查为纯代码实现，不调用 LLM。定制提示词禁止添加母版简历中不存在的经历。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 4,96 位贡献者
- 涨星:近 1 天 **+48**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 支持 API key（OpenAI/Anthropic/Gemini/DeepSeek/OpenRouter/Groq）或 Ollama 本地模型
- 经 MCP 服务器由 Claude Code、Cursor、Codex 驱动，无需产品自身 API key
- ATS 评分（关键词 40%/技能 20%/职位名 15%/完整性 15%/日期 10%）为无 LLM 的纯代码实现
- 9 种模板中 7 种提供可编辑的 pdfLaTeX 项目

## 适用场景

- 为每个职位描述定制一份简历副本
- 生成与简历内容一致的求职信
- 本地模型运行，简历数据不出本机
- 用 ATS 评分与解析检查优化简历格式

## 场景标签

`AI 写作` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L9: Free, open-source resume builder that tailors your resume (CV) to each job description. A self-hosted AI harness for
> L50: - **It runs on your machine.** It's a FastAPI backend, a Next.js frontend and a SQLite file, run from a clone of th
> L51: - **You choose the model.** Bring an API key for OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter or Groq, or run a 

## 星数曲线

```mermaid
xychart-beta
    title "srbhr/Resume-Matcher 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29455 --> 29827
    line [29486, 29511, 29515, 29513, 29521, 29527, 29557, 29569, 29579, 29586, 29594, 29602, 29611, 29638, 29643, 29642, 29646, 29670, 29680, 29695, 29710, 29723, 29730, 29742, 29785, 29796, 29796]
```

2026-12-03 29,486 → 2027-01-02 29,796（+310）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `760ed969b55c` · [字段定义](../../DATASET.md)*
