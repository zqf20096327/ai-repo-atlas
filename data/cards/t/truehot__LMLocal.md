# truehot/LMLocal

⭐ 38 · C# · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/truehot/LMLocal) · [官网](https://marketplace.visualstudio.com/items?itemName=7gsocvrdqco5wtvsp3nuym3pxrwnwxxr7yuow4ymkl5of6epygaa.LMLocal) · 个人维护

**给 VS 2022/2026 用户的本地优先 AI 编码助手扩展**

一个 Visual Studio 2022/2026 扩展（VSIX/Marketplace 安装），在 IDE 内提供聊天与 agentic 能力：默认只读、写操作需在设置中显式开启且全部改动可在 Changes 面板一键回滚。支持 LM Studio/Ollama/Jan/Llama.cpp/Unsloth 本地引擎与 Anthropic/OpenAI 及任意 OpenAI 兼容 API。含代码搜索/构建测试/审查等专用 subagent、本地 FIM 模型行内补全、C# 脚本工具（默认关闭）与 MCP 扩展。需用户自备已运行的模型后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读安全模式，写入工具显式开启并带一键回滚
- 支持 5 种本地引擎与云 API（含 Anthropic Messages API、OpenAI Responses API）
- 专用 subagent 各自独立模型，减少主模型 token 消耗
- 本地 FIM 模型提供最多 10 行行内补全；MCP（stdio/http）扩展外部工具

## 适用场景

- 在不切换应用的情况下在 VS 内与本地 LLM 聊天并修改代码
- 让 AI 读取报错列表或断点信息并解释原因
- 用本地 FIM 模型获得行内多行代码补全
- 通过 MCP 接入自定义外部工具

## 场景标签

`代码生成` `编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **LM Local** is an AI coding assistant for Visual Studio 2022/2026 with agentic capabilities. It works with local en
> L27: - **💬 Chat & Agentic Actions** – In‑IDE chat that can edit files, build and run tests; every change is shown in the
> L41: - [x] **An AI Backend / Provider** (choose one):

## 星数曲线

```mermaid
xychart-beta
    title "truehot/LMLocal 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-22"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 37, 38, 38]
```

2026-11-23 33 → 2026-12-22 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cc3239f353bb` · [字段定义](../../DATASET.md)*
