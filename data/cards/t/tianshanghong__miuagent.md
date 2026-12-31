# tianshanghong/miuagent

⭐ 10 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tianshanghong/miuagent) · [官网](https://miuagent.com/) · 个人维护 · 中文 README

**在浏览器中零安装运行 DeepSeek Harness agent 的工作区**

miuAgent 在浏览器 Web Worker 中完整运行 DeepSeek Harness（dsh）agent 运行时：无需安装 Node.js 或账号，内置每日免费额度可直接试用，也可切换自带 DeepSeek API key（BYOK）。会话与工作区经 OPFS 存储在本地设备，API key 存于独立 IndexedDB 密钥库并以哨兵值隔离于 agent 可见文件系统之外；内置双重沙箱的 Python 3.13（Pyodide）、Worker shell 与浏览器端远程 MCP 连接，支持 .tar.gz 备份导出/恢复。桌面 Chromium 支持本地文件夹挂载；浏览器运行时不支持 stdio MCP 与原生桌面工具。网关可自托管或用 BYOK 直连替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Web Worker 中完整运行 dsh agent 运行时，零安装零登录
- OPFS 本地持久化与 .tar.gz 备份导出/恢复
- IndexedDB 密钥库 + 哨兵值隔离，agent 无法读取真实 key 字节
- 双重沙箱 Pyodide Python 3.13 与浏览器端远程 MCP（Streamable HTTP 或 MV3 扩展桥接）

## 适用场景

- 不改本地环境、打开网页即试用 DeepSeek agent 运行时
- 在浏览器中运行 Python 脚本与 shell 工具的 agent 任务
- 跨浏览器/设备迁移 agent 会话与工作区文件
- 用自带 API key 自托管网关并隔离凭据

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: miuAgent is a **zero-install**, **browser-local** workspace that runs the full DeepSeek Harness (`dsh`) agent runtim
> L25: |Capability|miuAgent (Browser-Local)|`npx @deepseek-ai/dsh web` (Local Node.js)|Cloud VM / VPS|
> L47: - **Runtime model:** the dsh plugin tree and shell execute inside a dedicated browser Web Worker; browser storage A

## 星数曲线

```mermaid
xychart-beta
    title "tianshanghong/miuagent 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 11
    line [4, 7, 10, 10]
```

2026-12-27 4 → 2026-12-31 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `70f28613dca4` · [字段定义](../../DATASET.md)*
