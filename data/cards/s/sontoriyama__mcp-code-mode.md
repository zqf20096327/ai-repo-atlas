# sontoriyama/mcp-code-mode

⭐ 4 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/sontoriyama/mcp-code-mode) · [官网](https://www.npmjs.com/package/@sontoriyama/mcp-code-mode) · 个人维护

**把 N 个 MCP/CLI 调用合并为一轮的零依赖代码桥，削减上下文 token**

面向 MCP 生态的 CLI 桥接工具：将上游 stdio/HTTP/SSE MCP 服务器的工具目录折叠为 run_code/read_spill/list_tools 三个静态工具，单轮批量分发 N 个 MCP 或 CLI 调用，超长输出溢出到磁盘供分页与正则检索而非盲截断。默认在宿主 Node/Bun 上执行，可选 QuickJS-ng WASM 沙箱隔离不可信编排脚本；提供审计日志与每次运行配额（--max-tool-calls 等）。零 npm 依赖、无 Docker、无守护进程，要求 Node.js >= 20，兼容 Bun。面向在 Cursor、Claude Desktop、Codex CLI 等宿主中使用 MCP 的开发者与 CI/cron 脚本。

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

- 将上游 MCP 工具目录折叠为 3 个静态工具（~682 token），按需懒启动上游
- 单轮批量 N 个 MCP/CLI 调用，超长输出无损溢出到 0600 权限磁盘文件
- 可选 QuickJS-ng WASM 沙箱（fail-closed）与宿主侧配额/审计护栏
- 零 npm 依赖，Node >= 20 或 Bun 运行，提供 npm run bench 可复现基准

## 适用场景

- 为没有原生 Code Mode 的 MCP 宿主（Cursor/Claude Desktop 等）压缩工具目录上下文
- 单轮批量执行 gh/kubectl/docker 等多步 CLI 查询并过滤输出
- 不可信编排脚本放入 QuickJS 沙箱运行
- CI 或 cron 脚本中查询 MCP 服务器并输出紧凑 JSON

## 场景标签

 · 领域:LLM 基础设施/MCP 工具编排

## 证据(README 行号)

> L15: Portable MCP code mode (`Node.js >= 20` & `Bun`, `0` core npm deps, no Docker, no daemon) that collapses upstream M
> L17: - **Collapse & batch before context:** Collapse upstream stdio/HTTP/SSE MCP catalogs into 3 static tools (`run_code
> L28: > - **Use `mcp-code-mode` for:** **Cursor, Claude Desktop, Windsurf, Codex CLI** (MCP hosts without native Code Mod

## 星数曲线

```mermaid
xychart-beta
    title "sontoriyama/mcp-code-mode 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6e6e455873ed` · [字段定义](../../DATASET.md)*
