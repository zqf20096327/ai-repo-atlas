# INK-Q/agy-fast

⭐ 4,179 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/INK-Q/agy-fast) · 个人维护 · 中文 README

**为 Google Antigravity 降低延迟与 token 消耗的本地 MCP 加速插件**

面向 Google Antigravity（CLI `agy`、Desktop 2.0、IDE）的零依赖本地 MCP 插件，通过将高频搜索、多语言符号概要、原子多文件编辑与构建/测试检查合并为本地批量调用，并在会话开始时注入工作区快照，减少 LLM 回合数、计费 token 配额与上传流量。提供 Node.js 安装脚本、npm/npx 安装、git clone 到插件目录、单仓库安装等多种方式，不修补客户端二进制。要求 Node.js >= 20，可选 ripgrep 加速代码搜索。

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

- 提供 5 个本地 Stdio MCP 复合工具，单次调用批量执行多个逻辑操作
- SessionStart 钩子约 35–50 ms 注入 ≤1.5 KB 工作区快照
- 零运行时依赖，无需 npm install，附带离线基准 CLI
- 支持标准 MCP 主机以纯 MCP stdio 服务器方式挂载

## 适用场景

- 减少 Antigravity 编码 agent 的往返回合与等待时间
- 降低计费 token 配额与工具返回上传流量
- 在标准 MCP 宿主中复用同一套批量搜索/编辑/检查工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **`agy-fast`** is a zero-dependency, policy-compliant local MCP plugin for **Google Antigravity** (CLI `agy`, Deskt
> L63: #### Standalone Pure MCP Server (Any Standard MCP Host)
> L135: |**Local Stdio MCP Server**|`mcp_config.json` → `dist/mcp-server.mjs`|Persistent local process exposing 5 eagerly 

## 星数曲线

```mermaid
xychart-beta
    title "INK-Q/agy-fast 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 123 --> 4547
    line [491, 791, 1504, 1705, 1966, 2400, 2694, 2952, 3246, 3571, 3987, 4179]
```

2026-11-23 491 → 2026-12-06 4,179（+3,688）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c5a37266f456` · [字段定义](../../DATASET.md)*
