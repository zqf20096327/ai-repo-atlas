# lthoangg/OpenAgentd

⭐ 219 · TypeScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/lthoangg/OpenAgentd) · [官网](https://openagentd.dev) · 个人维护

**本地运行的桌面编码 agent 客户端：全程可视、自带模型**

在本地机器上运行编码 agent 的桌面应用：指定文件夹与任务后，agent 规划、读改文件、运行测试，并以 transcript 形式展示每次工具调用、diff、shell 输出与 token 成本。提供 Plan/Code 两种模式（只读计划可评论审批）、subagent 委派、MCP 服务器与插件扩展、Git 工作树与语言服务器诊断，另有 iPhone/Android 应用配对查看同一会话与 CLI 后端（agentd server/run）。Rust 后端单二进制，19 个内置模型提供商，支持本地 OpenAI 兼容服务器；服务器无内置 TLS，公网暴露需自建反向代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用、diff、成本全量流式展示，Reader 模式可折叠为仅答案
- Plan 模式只读探索并生成可评论审批的计划
- 19 个内置提供商，支持 Ollama 等本地 OpenAI 兼容服务器
- 单 Rust 二进制约 46 MB，会话与设置保留在本地

## 适用场景

- 让 agent 改代码并逐条审查 diff 后再提交
- 通过手机远程批准计划或回答 agent 的提问
- 在 CI 脚本中用 agentd run 跑代码审查并输出 JSON 结果

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: **OpenAgentd is a desktop app for running a coding agent on your own machine.** You give it a folder and a task. It
> L26: - **Your models, your keys.** 19 built-in providers: Anthropic, OpenAI, Gemini, OpenRouter, Bedrock, DeepSeek and m

## 星数曲线

```mermaid
xychart-beta
    title "lthoangg/OpenAgentd 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-21", "2026-11-25", "2026-12-04", "2026-12-05"]
    y-axis "stars" 211 --> 220
    line [214, 212, 217, 216, 217, 216, 217, 218, 219, 219]
```

2026-11-02 214 → 2026-12-05 219（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `06e02185573b` · [字段定义](../../DATASET.md)*
