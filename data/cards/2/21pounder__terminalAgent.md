# 21pounder/terminalAgent

⭐ 122 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/21pounder/terminalAgent) · 个人维护 · 中文 README

**终端内的 AI 编码代理：从想法到可运行代码，会话可续接**

运行在终端的 AI 编码代理（TypeScript/Node.js 22+，React+Ink 终端 UI），用户描述需求后由其浏览仓库、编辑文件、运行 shell 命令与测试并报告改动。关键机制包括：可续接的本地会话（JSONL 事件存储）、上下文压缩、项目记忆与任务列表、后台子代理、可复用 skills/slash commands、MCP 服务器接入、生命周期 hooks 与插件，以及基于权限规则的审批与可选 macOS/Linux 沙箱。安装目前以 Git 源码构建为主，npm 包在发布后可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话可保存与续接（anvil -c），支持上下文压缩与项目记忆
- 支持内置 provider 或 OpenAI-compatible 自定义网关，终端内查看 token 用量与费用
- 可扩展：后台子代理、skills、slash commands、MCP、hooks、插件
- 权限规则管理越权操作（工作区外写入、凭据文件、MCP 调用）

## 适用场景

- 在现有代码库中把粗糙想法变成第一版实现
- 让代理修复问题并自动运行相关测试验证
- 通过 anvil -c 续接上次未完成的长任务
- 接入自定义 OpenAI 兼容网关选择自己的模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Anvil is an AI coding agent that runs in your terminal. Describe what you want to build or fix, and it can explore t
> L23: - **Choose your model.** Use a built-in provider or an OpenAI-compatible gateway. Review account and model selectio
> L110: The terminal UI streams model responses from the agent loop. When a model requests a tool, the runtime checks perm

## 星数曲线

```mermaid
xychart-beta
    title "21pounder/terminalAgent 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 121 --> 123
    line [122, 122]
```

2026-12-10 122 → 2026-12-11 122（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6b4ed30b6b60` · [字段定义](../../DATASET.md)*
