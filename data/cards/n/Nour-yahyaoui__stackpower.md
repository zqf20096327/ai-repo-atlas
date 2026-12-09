# Nour-yahyaoui/stackpower

⭐ 5 · Rust · 推送 2026-12-04 · [GitHub](https://github.com/Nour-yahyaoui/stackpower) · 个人维护

**企业知识问答与工作流草案演示工作区（Rust 单机 demo）**

面向虚构公司 ESP4328 的单机演示工作区，含仪表盘、Memory Center、Data Center、Agent Chat、Workflow Forge 等模块。Agent 默认离线，对工资、库存、合同等主题返回带来源标注的确定性答案，并支持预定义只读 SQLite 查询；可选接入 Groq 或 Ollama 处理非数据库问题。工作流为规则生成的草案，不实际执行。仅覆盖原规范的部分范围，明确声明非生产可用，数据在服务器端不加密存储且无认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 默认离线，返回带来源标注的确定性答案
- 可选接入 Groq（HTTPS chat-completions）或 Ollama（/api/chat）
- 可选文档 worker 队列处理 PDF、图片、表格与文本任务
- Rust 渲染 HTML，无需 Node.js 构建即可运行

## 适用场景

- 以来源标注方式探索内置的企业示例知识
- 本地演示带数据库只读查询的 agent 对话
- 起草人工审批的工作流步骤草案

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **Your company memory, data center, and workflow forge.** StackPower is an early demo of a workspace for exploring c
> L37: - The agent returns deterministic, source-labelled answers for payroll, inventory, COD, customer order payments, su
> L63: All model request construction, HTTP sending, response parsing and provider-specific configuration are in **`web/sr

## 星数曲线

```mermaid
xychart-beta
    title "Nour-yahyaoui/stackpower 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-02 3 → 2026-12-09 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `3fa56816b346` · [字段定义](../../DATASET.md)*
