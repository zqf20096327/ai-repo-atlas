# arkady7173/google-genkit

⭐ 573 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/arkady7173/google-genkit) · [官网](https://arkady7173.github.io/google-genkit/) · 组织维护

**面向开发者构建生成式 AI 应用流程的开源框架（Windows 指南）**

Google Genkit 是 Google 维护的开源 AI 应用框架，用于构建生成式应用流程。提供 TypeScript 与 Go SDK，通过插件注册模型 provider（如 Google AI、OpenAI），以 genkit init 初始化项目、genkit start 启动本地开发者 UI；支持 Dotprompt 模板将提示文本与代码分离，trace 查看器逐条检查 prompt 与工具调用，流可用 Zod schema 校验输入输出并导出为普通函数由 HTTP handler 封装交付。本 README 以访谈形式描述一位物流软件工程师的 Windows 10/11 日常使用流程，并附参考页链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TypeScript 与 Go SDK，插件式模型 provider 接入（genkit init 后单文件注册）
- 本地开发者 UI 支持流运行、单流重跑与 trace 调试
- Dotprompt 模板将提示文本与代码分离
- Zod schema 校验流输入输出，流可导出为可调用函数

## 适用场景

- 将支持工单和货运记录转为结构化摘要与回复草稿
- 在本地开发者 UI 中调试 prompt 和工具调用的 trace
- 以 Zod schema 约束模型输出并交付为 HTTP 接口

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5:  Google Genkit, AI flow framework, TypeScript and Go SDKs, local developer UI, generative app tooling
> L19: A staff engineer at a small logistics software shop, on Google Genkit for about eighteen months, builds internal to
> L31: `genkit init` scaffolds the project, then the engineer picks a plugin, usually the Google AI or OpenAI provider, an

## 星数曲线

```mermaid
xychart-beta
    title "arkady7173/google-genkit 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 625
    line [45, 175, 257, 371, 439, 507, 564, 573, 573]
```

2026-12-24 45 → 2027-01-02 573（+528）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d7bed0168404` · [字段定义](../../DATASET.md)*
