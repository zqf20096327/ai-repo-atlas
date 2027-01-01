# VascendTechnologies/opentalos

⭐ 7 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/VascendTechnologies/opentalos) · [官网](https://vascendtechnologies.github.io/opentalos/) · 组织维护

**终端里的编码 agent：接任意模型，管理项目记忆与权限**

用 TypeScript 从零编写、零运行时依赖的终端编码 agent：读取代码、生成计划、编辑文件并运行测试验证，用户通过六种权限模式控制自主程度。项目记忆、会话历史与大体积工具输出存于磁盘的 .talosmem 图结构与 Markdown 文件，按需取回以控制上下文窗口与 token 消耗。支持 20+ 模型提供商与账号登录，兼容 Claude Code/Codex 的 MCP 服务器、插件与 hooks，提供多 agent 并行、VS Code 扩展、SDK/RPC 远程驱动，以及 npm、Linux/Windows 安装脚本与源码三种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种权限模式（normal/acceptEdits/plan/auto/dontAsk/bypassPermissions）分层控制
- 20+ 模型提供商、OpenAI 兼容端点及 Claude Code/Codex/ChatGPT 账号登录
- AES-256-GCM 加密 vault 管理密钥，模型输出中自动掩码
- MCP、插件、skills、hooks 直接安装 Claude Code 与 Codex 包

## 适用场景

- 在终端用自然语言让 agent 修改代码并自动跑测试
- 多个 agent 各自带上下文与模型并行处理不同工作流
- 长会话中通过 prompt cache 与磁盘归档降低 token 费用
- 在 CI 中以 GitHub Action 运行带花费上限的自动化任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Written from scratch, with zero runtime dependencies. Bring any model: Claude, GPT, Gemini, a local one or your Cl
> L100: ## Supported models
> L212: Talos is written from scratch in TypeScript with zero runtime dependencies. One agent loop serves every interface,

## 星数曲线

```mermaid
xychart-beta
    title "VascendTechnologies/opentalos 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-31 7 → 2027-01-01 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `139f58347ff3` · [字段定义](../../DATASET.md)*
