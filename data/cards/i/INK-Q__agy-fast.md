# INK-Q/agy-fast

⭐ 5,876 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/INK-Q/agy-fast) · 个人维护 · 中文 README

**给 Google Antigravity 提速的本地 MCP 插件：降低延迟与 token 消耗**

面向 Google Antigravity（CLI/Desktop/IDE）的零依赖本地 MCP 插件，通过将高频搜索、多语言符号概要、多文件原子编辑与构建/测试检查合并为批量本地调用，并在会话启动时注入一次工作区快照，减少 LLM 回合数、计费 token 配额与上传流量。README 给出基于 55 个真实会话（8,446 回合）的瓶颈分析与 10 天清洗后转录的基准数据。提供一键安装脚本、npm 安装、git clone、纯 stdio MCP 模式与按仓库团队安装；更新默认仅通知、需手动执行。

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

- 批量 MCP 工具：单次调用平均合并 4.89 个逻辑操作
- SessionStart 钩子在 35–50ms 内注入 ≤1.5KB 工作区快照
- ≤8.8KB 内联上限，0 磁盘溢出、不修改客户端二进制
- 支持任意标准 MCP 宿主以纯 stdio 服务器方式挂载

## 适用场景

- 在 Antigravity 中运行大型多文件重构时减少回合等待
- 为团队按仓库安装统一的 agent 工具插件
- 在第三方 MCP 宿主中复用同一套批量搜索/编辑/检查工具
- 用离线基准 CLI 对比接入前后的转录表现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **`agy-fast`** is a zero-dependency, policy-compliant local MCP plugin for **Google Antigravity** (CLI `agy`, Deskt
> L86: #### Standalone Pure MCP Server (Any Standard MCP Host)
> L158: |**Local Stdio MCP Server**|`mcp_config.json` → `dist/mcp-server.mjs`|Persistent local process exposing 5 eagerly 

## 星数曲线

```mermaid
xychart-beta
    title "INK-Q/agy-fast 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 6414
    line [491, 791, 1504, 1705, 1966, 2400, 2694, 2952, 3246, 3571, 3987, 4179, 4346, 4669, 5137, 5325, 5463, 5528, 5585, 5704, 5768, 5876]
```

2026-11-23 491 → 2026-12-18 5,876（+5,385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9ff0c11aad9b` · [字段定义](../../DATASET.md)*
