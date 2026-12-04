# INK-Q/agy-fast

⭐ 3,571 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/INK-Q/agy-fast) · 个人维护 · 中文 README

**Google Antigravity 的本地 MCP 加速插件，降低延迟与 token 配额消耗**

为 Google Antigravity（CLI/Desktop 2.0/IDE）提供的零依赖本地 MCP 插件：将高频搜索、多语言符号大纲、原子化多文件编辑、构建/测试检查合并为批量本地调用，并在会话启动时注入一次工作区快照。README 提供基于 55 个真实会话（8,446 LLM turns、17,302 tool calls）的分析与 10 天脱敏转写基准数据，声明 LLM turns -33.7%、计费配额 -31.5%、上传流量 -39.7%，且不改动原生 UI、diff 查看器与安全检查。支持独立 stdio MCP 服务器挂载到第三方 MCP host，自带离线基准 CLI。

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

- 5 个组合式 MCP 工具：batch_search、quick_outline/read_slices、apply_edits、run_checks
- SessionStart hook 注入 ≤1.5 KB 工作区快照（~35–50 ms）
- 零运行时依赖的预构建 ESM bundle，Node.js >= 20 即可运行
- 离线 benchmark CLI 可在本地转写上复测（node dist/benchmark.mjs analyze --local）

## 适用场景

- 在 Antigravity 中减少 coding agent 的往返轮次与 token 消耗
- 第三方 MCP host 通过 npx 挂载纯 MCP 服务器使用批量工具
- 用本地转写数据量化优化前后的配额与流量差异

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **`agy-fast`** is a zero-dependency, policy-compliant local MCP plugin for **Google Antigravity** (CLI `agy`, Deskt
> L135: |**Local Stdio MCP Server**|`mcp_config.json` → `dist/mcp-server.mjs`|Persistent local process exposing 5 eagerly 

## 星数曲线

```mermaid
xychart-beta
    title "INK-Q/agy-fast 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 183 --> 3879
    line [491, 791, 1504, 1705, 1966, 2400, 2694, 2952, 3246, 3571]
```

2026-11-23 491 → 2026-12-04 3,571（+3,080）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `df83ed8ea181` · [字段定义](../../DATASET.md)*
