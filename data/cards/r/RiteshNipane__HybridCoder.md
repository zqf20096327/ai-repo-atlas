# RiteshNipane/HybridCoder

⭐ 3 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/RiteshNipane/HybridCoder) · 个人维护

**本地优先的多模型编程助手：云模型规划、本地模型改码**

React 前端加 FastAPI 后端的编程助手，针对选定项目工作区提供流式对话与代码修改。编排器对请求分类并检索相关文件，路由到 Gemini、NVIDIA NIM 云模型或本地 Ollama 模型，支持 AUTO/LOCAL/云+本地等多种路由模式。编辑采用精确 search/replace 补丁并在写入前校验格式，改后自动运行相关测试，失败时最多两次本地修复加一次云修复。要求 Windows 10/11、Python 3.11+、Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云模型规划+本地 Qwen 实现的多模型工作流与回退链
- 补丁唯一性校验与失败恢复，支持 Python AST/JSON/TOML/XML 解析
- 编辑后自动运行测试，失败带回溯进行有界修复重试
- 本地 SQLite 记录模型用量，task_runs.jsonl 记录运行遥测

## 适用场景

- 在本地工作区对话并让模型直接修改、验证代码
- 没有云 API 时用 Ollama 本地模型完成小规模代码修改
- 用内置 20 任务基准脚本测量工作流的通过率与耗时

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: HybridCoder is a local-first, multi-model coding assistant for chatting about software and working in a selected pro
> L38: - Routes requests through Gemini, NVIDIA NIM, and local Ollama models, with configurable provider modes and fallbac
> L71: - `GEMINI+LOCAL` or `NVIDIA+LOCAL`: the selected cloud expert plans; local Qwen implements code changes.

## 星数曲线

```mermaid
xychart-beta
    title "RiteshNipane/HybridCoder 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8c7519d5b13f` · [字段定义](../../DATASET.md)*
