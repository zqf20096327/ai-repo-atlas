# steipete/oracle

⭐ 4,085 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/steipete/oracle) · [官网](https://askoracle.sh) · 个人维护

**面向开发者的 CLI/MCP 工具：打包上下文向多模型发起二次审查**

Oracle 是一个 CLI 与 MCP 服务器，将用户选择的提示与文件打包后通过 API 或已登录浏览器会话发送给 AI 模型，结果作为会话存储。面向需要第二模型审查的开发者与编码 agent。机制包括：--render 本地预览上下文包、--file 支持 glob 与排除、API/browser/render 三种引擎路径、会话后台运行与 --followup 追问、--models 多模型并跑并记录用量与成本。运行需 Node.js 24+，API 模式需配置对应 provider 密钥。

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

- --render 模式无需凭证即可本地预览 prompt 与文件包
- API 模式支持 OpenAI/Azure/Anthropic/Gemini/xAI/OpenRouter 等端点
- browser 模式复用已登录的 ChatGPT/Gemini 浏览器会话
- --models 多模型并跑并记录每模型的用量、成本与输出

## 适用场景

- 让第二模型基于真实项目文件做代码审查
- 通过 MCP 将模型咨询集成到 Claude Code/Cursor 等 agent
- 多模型并跑对比各模型对同一问题的回答与成本

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Oracle is a CLI and MCP server that bundles a prompt with the files you select, sends that context to an AI model t
> L68: API mode supports OpenAI, Azure OpenAI, Anthropic, Gemini, xAI, OpenRouter, and compatible endpoints. The API defau
> L97: For agent integrations, run the `oracle-mcp` stdio server or install the Oracle skill from this repository. See MCP

## 星数曲线

```mermaid
xychart-beta
    title "steipete/oracle 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 4063 --> 4087
    line [4065, 4066, 4067, 4068, 4069, 4070, 4073, 4074, 4075, 4074, 4072, 4076, 4077, 4076, 4077, 4080, 4081, 4084, 4083, 4085, 4085]
```

2026-11-12 4,065 → 2026-12-11 4,085（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b57ce4d746da` · [字段定义](../../DATASET.md)*
