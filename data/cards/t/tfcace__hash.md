# tfcace/hash

⭐ 33 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/tfcace/hash) · [官网](https://runhash.dev) · 个人维护

**内嵌 AI 语法的 shell：命令行里用 ?? 调用 AI 代理**

用 Go 编写的 shell（Harness Assisted SHell），提供编辑器式多行输入、Helix 键位、SQLite 全文搜索历史、智能补全等 shell 基础能力；通过在命令中插入 `??` 调用 AI 代理：代理可经用户逐次授权后自行执行工具、流式回答或返回待确认命令，并支持同会话逐轮追问。代理侧通过 ACP 协议接入 Claude Code、Cursor CLI、Gemini CLI，或连接 Ollama 风格 HTTP 服务；权限批准按项目/全局/会话作用域，错误修复学习与数据均留在本地，无遥测与登录。仅支持本地终端，不支持 SSH，官方仅测试过 macOS+Ghostty+Claude 组合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任意 ACP 代理或 Ollama 风格 HTTP 服务均可接入，`??` 即可求助
- 代理工具调用需逐次 allow/deny 授权，批准作用域可按项目/全局/会话
- 重复错误修复本地学习后即时建议，不经代理调用
- SQLite 全文搜索历史、Helix 键位、Starship/zoxide/direnv/fzf 兼容

## 适用场景

- 在终端里用自然语言让代理执行文件查找等操作
- 切换到 hash 作为登录 shell 日常使用
- 本地优先、不希望数据离开机器的 AI 命令行辅助

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Harness Assisted SHell** — a Go shell with editor-style input, Helix keybindings, and agent-agnostic AI integratio
> L32: - **Agent-agnostic** — any ACP agent (Claude Code, Cursor CLI, Gemini CLI) over stdio, or Ollama-style HTTP model s
> L17: Hash is a shell that treats AI as a first-class citizen without locking you into any particular model or vendor. Dr

## 星数曲线

```mermaid
xychart-beta
    title "tfcace/hash 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-11 33 → 2026-12-10 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `191749a9049f` · [字段定义](../../DATASET.md)*
