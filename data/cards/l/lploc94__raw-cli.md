# lploc94/raw-cli

⭐ 110 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/lploc94/raw-cli) · [官网](https://raw.tlelabs.com) · 个人维护

**可 fork 的 agent 运行框架：工具循环/会话/审批均以文件定制**

一个以 npm 包分发的 agent harness：内置可运行的 agent 循环、上下文压缩、会话保存、审批策略、终端 REPL、本地浏览器 dashboard 与 Agent Client Protocol（ACP）。工具、技能、钩子与策略均以文件形式存在，用户通过复制和编辑来构建内部 agent、编码 agent 或运维 agent。支持通过 openai/anthropic/google 等线协议接入任意模型端点，也可将 Claude Code、Codex 等外部 CLI 声明为后端。需 Node.js 22.13+ 与 Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个内置工具以可编辑插件形式提供，支持 fork 修改
- Skills 为 Markdown 文件，agent 按需列出并加载
- 支持 stdio 与 Streamable HTTP 两种 MCP 传输
- agent 可打包为 .rawpkg 归档在团队间分发安装

## 适用场景

- 基于已有循环快速搭建团队内部 agent
- 定制工具与策略构建自己的编码 agent
- 通过 dashboard 审批与查看 agent 的工具调用活动
- 把配置好的 agent 连同工具技能打包给同事使用

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: `raw` is the agent harness you can fork. The parts every agent needs already work: the tool loop, context compaction
> L15: Each agent selects ordered tools, skills and hooks, and can supply a system prompt, so a request carries only what 
> L61: `provider` names the service; `method` selects its wire API (`openai-chat-completions`, `openai-responses`, `anthro

## 星数曲线

```mermaid
xychart-beta
    title "lploc94/raw-cli 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-12-03", "2026-12-04"]
    y-axis "stars" 106 --> 111
    line [107, 108, 109, 110, 110]
```

2026-11-01 107 → 2026-12-04 110（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7aa27ce2edb2` · [字段定义](../../DATASET.md)*
