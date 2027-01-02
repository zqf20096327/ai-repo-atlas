# delusional-png/gemini-neon-termux

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/delusional-png/gemini-neon-termux) · 个人维护

**在 Android Termux 上运行 MCP 服务器，接入 Gemini/Claude 等远程 AI 客户端**

基于 Wizhill05/agy-at-home 改造的 Android+Termux MCP 桥接工具：在手机上启动 Streamable HTTP MCP 服务器（含 OAuth 2.1 动态客户端注册），通过 ngrok 静态域名暴露给 Gemini、Claude、ChatGPT、Cursor、VS Code 等远程客户端，使其作为编码/Shell Agent 操作 Termux 工作区，提供 6 个文件与命令工具。内置省 token 输出上限、隐私目录屏蔽与 Shell 安全防护；默认运行在 Ubuntu proot 中以规避 Android seccomp 与 DNS/CA 问题，另支持 native 模式。依赖 ngrok 免费静态域名，工具仅在 agy-start 运行时可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准 Streamable HTTP MCP + OAuth 2.1，一次配对静态域名长期复用
- 6 个核心工具（list_files/read_file/edit_file/write_file/search/run_command）
- 省 token 输出上限与隐私/Shell 安全护栏（隐藏目录屏蔽、破坏性命令拦截）
- keep-alive、watchdog 与 stale-session 恢复等防断连设计

## 适用场景

- 在无 PC 环境下让 AI 客户端在手机上完成编码、Git 与 Shell 任务
- 通过现有 AI 订阅的远程 MCP 连接器操作 Termux 工作区
- 需要固定 MCP URL 避免反复复制粘贴隧道地址

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Connect Gemini (including Gemini Neon), Claude, ChatGPT, Cursor, or any MCP-compatible AI agent to your Android Te
> L30: 2. **MCP Server (`server.py` on `127.0.0.1:8791`):** Runs either inside Ubuntu `proot` (default) or directly in nat
> L82: 3. An **MCP-compatible AI client** that supports remote MCP + OAuth 2.1 (e.g. **Gemini** with Custom Connectors at 

## 星数曲线

```mermaid
xychart-beta
    title "delusional-png/gemini-neon-termux 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `92bef9acf4f1` · [字段定义](../../DATASET.md)*
