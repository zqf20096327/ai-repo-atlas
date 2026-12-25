# sumitsingh4411/repo-agent

⭐ 10 · 推送 2026-10-26 · [GitHub](https://github.com/sumitsingh4411/repo-agent) · [官网](https://marketplace.visualstudio.com/items?itemName=SUMITKUMARSINGH.free-repo-agent) · 个人维护

**免费 VS Code AI 编程代理：仓库级对话、多文件编辑与代码审查**

VS Code 扩展形态的 AI 编程代理：索引整个仓库做上下文注入的对话，自主跨文件编辑并以 Keep/Undo 内联确认，运行终端命令需批准，编辑后自动跑 typecheck/build 并修复错误。支持 DeepSeek 模型切换（含 thinking mode）、任意 OpenAI 兼容端点、截图转组件的视觉输入、MCP 插件扩展、计划模式、检查点回滚、行内补全、AI commit message 与 staff-engineer 式代码审查。自带 Key 按量付费，无订阅。终端 CLI 随扩展附带。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主代理：跨文件编辑、命令执行、自动验证并自修复
- 仓库索引注入上下文 + 项目知识简报与 memory.md
- MCP 插件（本地/远程）与计划模式、检查点回滚
- 终端 CLI（--continue/--resume/--plan）与行内补全

## 适用场景

- 在 VS Code 里让代理完成多文件改动并自动跑测试
- 粘贴 UI 截图生成组件代码
- 提交前对暂存变更做多维度代码审查
- 在终端里不打开 VS Code 跑同一代理

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L33: > **Free Repo Agent** brings a Claude/Cursor/Cline-style **agent** into VS Code. It indexes your whole repository, 
> L152: **1. Get a DeepSeek API key** → platform.deepseek.com/api_keys — pay-as-you-go, a few dollars lasts a long time.

## 星数曲线

```mermaid
xychart-beta
    title "sumitsingh4411/repo-agent 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9e75a27e0b0b` · [字段定义](../../DATASET.md)*
