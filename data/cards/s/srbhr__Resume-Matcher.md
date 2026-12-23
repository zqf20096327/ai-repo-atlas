# srbhr/Resume-Matcher

⭐ 29,680 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/srbhr/Resume-Matcher) · [官网](https://resumematcher.fyi/) · 个人维护

**求职者本地定制简历与求职信的 AI 工具**

自托管的开源简历定制应用：用户上传主简历（PDF/DOCX），粘贴目标职位描述，由 LLM 生成针对该职位的简历修改建议、求职信与面试准备内容，并导出可被 ATS 解析的 PDF。ATS 评分与 ATS 检查为纯代码实现（不调用 LLM），定稿提示词禁止添加主简历中不存在的经历。架构为 FastAPI 后端 + Next.js 前端 + SQLite，支持 100+ 模型（API key 或 Ollama 本地运行），也可通过 MCP 由 Claude Code 等编码代理驱动。要求 Python 3.14+、Node.js 26.13.1 与 uv。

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

- 针对职位描述定制简历、生成求职信与面试准备内容
- ATS 评分/检查与关键词高亮均为纯代码路径，无 LLM 调用
- 支持 API key 云端模型或 Ollama 本地模型，数据留存本地 SQLite
- MCP 服务器支持 Claude Code/Cursor/Codex 驱动写入

## 适用场景

- 为每个投递的职位定制一份主简历副本
- 根据职位描述生成 200–300 词的求职信
- 投递多个岗位时用队列批量后台定制
- 用 ATS 检查确认 PDF 可被招聘系统正确解析

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L33: You keep one master resume, and Resume Matcher tailors a copy of it to each job you apply for. To set it up, see Ho
> L100: Paste a job description, and Resume Matcher tailors your master resume to that role. You stay in charge of the res

## 星数曲线

```mermaid
xychart-beta
    title "srbhr/Resume-Matcher 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 29352 --> 29709
    line [29381, 29399, 29419, 29428, 29440, 29443, 29453, 29463, 29486, 29511, 29515, 29513, 29521, 29527, 29557, 29569, 29579, 29586, 29594, 29602, 29611, 29638, 29643, 29642, 29646, 29670, 29680]
```

2026-11-24 29,381 → 2026-12-23 29,680（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `530fb5a52af7` · [字段定义](../../DATASET.md)*
