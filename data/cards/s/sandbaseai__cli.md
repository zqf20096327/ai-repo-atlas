# sandbaseai/cli

⭐ 184 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/sandbaseai/cli) · [官网](https://sandbaseai.github.io/cli/) · 组织维护 · 中文 README

**为 26 种 AI 客户端接入 3900+ 模型与 API 的 CLI/MCP 网关**

SandBase CLI 通过本地 MCP 桥接与命令行，把 Cursor、Claude Code、Codex 等 26 个 AI 客户端连接到 3,900+ 模型与数据 API。提供 catalog 离线浏览、discover/inspect/run 的可审计工作流（调用前显示价格）、run 状态与余额查询；数据 API 每组织每日 100 次免费额度，模型按调用或每百万 token 计费。需 Node.js 20+，通过 npm tgz 或 Homebrew 安装，一次浏览器授权后密钥以 0600 权限本地保存，无后台进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 MCP 连接同时接入模型与数据 API，无需逐家注册
- discover→inspect→run 工作流：调用前读取 schema、价格与执行要求
- catalog --json 只读离线浏览兼容目录，无需账号
- run 状态、成本记录与余额查询，支持异步 run_id 续查

## 适用场景

- 在终端里为 agent 任务发现并比价可用的图像/LLM 模型
- 给多个 AI 编码工具统一配置同一套 MCP 工具
- 搜索、社媒、电商、金融类数据 API 的按量调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  SandBase CLI and MCP server for 26 AI clients. Search 3,900+ models and APIs, inspect prices, and track runs from y
> L14:  SandBase CLI connects AI clients to 3,900+ AI models and APIs
> L187: |**AI Models**|GPT, Claude, Gemini, DeepSeek, Qwen, Llama|Run any model without managing keys|

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/cli 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-05", "2026-12-27"]
    y-axis "stars" 183 --> 187
    line [186, 185, 184, 184]
```

2026-11-28 186 → 2026-12-27 184（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `92fbdb8ea189` · [字段定义](../../DATASET.md)*
