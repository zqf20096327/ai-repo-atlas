# Han-maker-wp/xuexitong-cli-skill

⭐ 14 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Han-maker-wp/xuexitong-cli-skill) · [官网](https://shiyehub.studio/xuexitong/) · 个人维护 · 中文 README

**给 AI Agent 操作学习通的 CLI+技能包：查作业暂存答案**

面向 AI Agent 的超星学习通工具包，含两种形态：cli-xuexitong 提供纯只读的确定性 CLI，直接调网页版 HTTP 接口输出 JSON（查课程/作业/截止/题目、导出待办，带 119 个测试）；skills/xuexitong 是遵循 Agent Skills 规范的浏览器技能，覆盖 AI 逐题作答并暂存、课件直链下载、成绩与通知查询、签到提醒等写入操作。设计上提交权保留给用户，自动提交、伪造签到证据、内置题库列为红线。安装方式为拷贝技能目录或插件市场。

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

- CLI 只读接口输出结构化 JSON，支持 REPL 与 --json，适配 agent 解析
- Skill 遵循 Agent Skills 开放规范，操作网页版学习通
- AI 作答仅暂存并输出答案审核单，提交由用户手动完成
- 列出功能风险分级与明确红线（不自动提交、不伪造签到证据、不做题库）

## 适用场景

- 用自然语言让 Agent 汇总各课程未交作业与截止时间
- AI 辅助作答作业并暂存，人工审核后再提交
- 批量下载学习通课件 PPT/PDF 直链
- 把学习通接入支持 MCP 的 AI 客户端做高频只读查询

## 场景标签

 · 领域:教育/学习工具与 Agent 技能

## 证据(README 行号)

> L1: # 学习通 CLI + Skill — AI Agent 的超星/学习通工具包
> L12: 遵循 Agent Skills 开放规范 的技能包(SKILL.md),让 AI Agent 熟练操作**网页版学习通**(i.chaoxing.com):
> L43: |把学习通接进 Claude Desktop 这类只认 MCP 的客户端|chaoxing-mcp|

## 星数曲线

```mermaid
xychart-beta
    title "Han-maker-wp/xuexitong-cli-skill 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 14, 14]
```

2026-12-20 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f27d5a2d8cbf` · [字段定义](../../DATASET.md)*
