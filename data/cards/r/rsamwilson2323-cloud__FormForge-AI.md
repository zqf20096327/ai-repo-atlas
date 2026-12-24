# rsamwilson2323-cloud/FormForge-AI

⭐ 6 · Batchfile · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rsamwilson2323-cloud/FormForge-AI) · 个人维护

**把自然语言描述自动生成 Google 表单的 n8n 工作流**

基于 n8n 的工作流项目：用户通过 n8n 聊天触发器输入自然语言表单需求，LangChain Agent 结合 Groq 托管的 Llama 3.3 70B 与 GPT-OSS 120B 生成含标题、描述、题目、题型、必填项与选项的结构化 JSON，经 JavaScript 节点转换为 Google Forms API 请求，直接在用户 Google 账号中创建表单并返回填写与编辑链接。需自备 n8n 环境、Groq API 凭据与 Google OAuth 2.0 凭据，支持 8 种题型，Email 题型以短文本实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言输入经 LangChain Agent 生成完整表单结构
- Groq 托管的 Llama 3.3 70B 与 GPT-OSS 120B 双模型分工（推理/结构化输出）
- 通过官方 Google Forms API 自动创建表单并返回 respondent/editor 链接
- 内置 API 错误检测与 OAuth 配置排查提示

## 适用场景

- 快速生成学生/活动报名表单
- 创建客户或工作坊反馈问卷
- 在 n8n 自动化流程中批量产出结构化 Google 表单

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An intelligent, AI-powered Google Forms generator that transforms natural-language prompts into complete, structured
> L47: |FormForge AI Agent|LangChain Agent|Understands requirements and generates form structure|
> L50: |Groq Chat Model|Groq LLM|Supports structured output generation|

## 星数曲线

```mermaid
xychart-beta
    title "rsamwilson2323-cloud/FormForge-AI 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-16 4 → 2026-12-24 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c63d3eaab455` · [字段定义](../../DATASET.md)*
