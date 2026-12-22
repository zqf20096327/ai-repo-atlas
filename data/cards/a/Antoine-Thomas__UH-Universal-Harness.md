# Antoine-Thomas/UH-Universal-Harness

⭐ 23 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Antoine-Thomas/UH-Universal-Harness) · 个人维护

**本地优先的桌面 agent harness：对话、记忆图、遥测与工具执行**

由两个程序组成：UH（uh-harness）提供 agent 循环、工具、记忆、会话与 cockpit UI；可选的 UHB（uhb-harness）后端负责模型路由、工具目录、审批门与本地大脑（RAG、SiYuan），两者经 loopback HTTP 通信。会话存 SQLite 全文检索，工具集以 JSON schema 声明契约，写操作经单次 nonce 与文件状态哈希校验的审批机制，危险工具默认关闭。唯一运行时依赖 httpx，Python ≥ 3.10，首次启动无需账号与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实 agent 循环：run_turn 执行模型请求的工具并回馈结果，硬性 max_iterations 预算
- 带回退链的路由：Ollama 优先，再 Cloudflare/DeepSeek/本地网关，每次切换打印原因
- 审批安全机制：单次 nonce 覆盖动作与目标文件 SHA-256 状态，文件变动即拒绝执行
- cockpit 三栏窗口：记忆图、决策轨迹、遥测、MCP 服务器管理，仅绑定 127.0.0.1

## 适用场景

- 在桌面本地运行一个可选本地模型、带工具调用能力的 agent
- 需要审批门与路径白名单约束的文件/终端自动化
- 管理本地 Ollama 模型与多 provider 密钥的路由切换
- 通过 MCP 接入外部工具服务器并统一审计

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: |**UH** — `uh-harness`|The harness: agent loop, tools, memory, sessions, cockpit, CLI|Python ≥ 3.10|
> L22: |**UHB** — `uhb-harness`|The backend: model routing, tool catalogue, approval gate, local brain (RAG, SiYuan)|Pytho
> L28: - **A real agent loop, not a chat wrapper.** `run_turn` executes the tools the model asks for,

## 星数曲线

```mermaid
xychart-beta
    title "Antoine-Thomas/UH-Universal-Harness 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-15", "2026-12-22"]
    y-axis "stars" 20 --> 24
    line [22, 21, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7cfbcbf18605` · [字段定义](../../DATASET.md)*
