# gabrielmaialva33/winx-code-agent

⭐ 42 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gabrielmaialva33/winx-code-agent) · [官网](https://crates.io/crates/winx-code-agent) · 个人维护

**为远程 AI agent 提供持久开发环境的 Rust MCP 运行时**

以 Rust 实现的 MCP 运行时，将远程 AI agent（ChatGPT 等 MCP 客户端）接入其本身无法直接触达的本地或远程开发环境。提供持久化 PTY 会话（HTTP 断连后可恢复）、受控文件编辑（单一 EditFiles 工具、原子提交、可撤销）、token 预算化的输出压缩与代码导航。主部署路径为绑定 loopback、要求强 bearer token 的 Streamable HTTP 端点，stdio 供本地客户端使用；分离的 winxd 控制面与 winx-guardian 进程保障会话跨重启存活。以 cargo install 分发，支持 Linux/macOS/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化 PTY 会话，跨 HTTP 断连与守护进程重启恢复
- 单一 EditFiles 受控编辑协议：原子批次、验证、撤销
- token 预算化输出：终端渲染去噪、无损折叠重复行
- 三种工作区模式（wcgw/architect/code_writer）与可选 Landlock 沙箱

## 适用场景

- 让云端 agent 在我的本地开发环境执行命令与编辑文件
- 在 ChatGPT 等托管客户端中复用本地终端会话
- 为多个 MCP 客户端提供同一个持久化开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15:  An MCP runtime that connects remote AI agents to the development environments they cannot reach on their own.
> L26: Winx is an **MCP runtime that connects remote AI agents** (ChatGPT and other MCP clients) to local or remote
> L36: On Linux, macOS, and native Windows, Winx separates the MCP adapter from the processes that own each PTY. `winxd`

## 星数曲线

```mermaid
xychart-beta
    title "gabrielmaialva33/winx-code-agent 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-17", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-03 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ec03f14e4d9b` · [字段定义](../../DATASET.md)*
