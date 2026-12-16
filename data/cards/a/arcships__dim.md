# arcships/dim

⭐ 683 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/arcships/dim) · [官网](https://dimagent.com) · 组织维护

**在终端里运行的插件化通用 agent，可自主扩写工具**

基于事件驱动 Timeline 与全插件化 runtime 的通用 agent 范式，以 Rust 编写的终端 CLI 形态发布（npm 包 dimcode）。插件可用 Rust/TypeScript/Python 编写，agent 可在会话内为自己生成新工具插件、加载并在同会话中编辑重载。通过 Aimux 接入 OpenAI/Anthropic/Gemini 等聊天协议端点，支持 ACP 与 MCP 协议、只读权限模式、分支会话与持久化 App Server。限制：当前处于 Rust alpha/beta 阶段，npm 包名 dim 为无关包，须用 dimcode/dimcode-alpha 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 可在会话内为自己编写、加载并热重载 TypeScript 工具插件
- Rust/TypeScript/Python 插件通过命名服务跨语言调用
- 只读权限模式：允许工作区读取、拒绝文件写入与 shell 命令
- Aimux 网关连接 OpenAI/Anthropic/Gemini 及兼容端点，支持 ACP 与 MCP

## 适用场景

- 在终端里让 agent 调查代码库并只读分析测试覆盖
- 为 agent 动态编写新工具插件以扩展其能力
- 通过 ACP 客户端或 MCP 服务器扩展 agent 的接入方式

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Dim is a paradigm for general-purpose agents that grow into the environments they inhabit.**
> L11: An event-driven Timeline connects what an agent senses to what it does next. The runtime is built entirely from plu
> L79: |Model providers|Aimux connects the harness to OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "arcships/dim 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 679 --> 684
    line [680, 681, 682, 683, 682, 683]
```

2026-12-05 680 → 2026-12-16 683（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `84d7d80144df` · [字段定义](../../DATASET.md)*
