# mrsladoje/sweet-search

⭐ 127 · JavaScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/mrsladoje/sweet-search) · [官网](https://www.npmjs.com/package/sweet-search) · 个人维护

**为 AI 编码 agent 提供本地代码检索的 CLI/MCP 工具集**

面向 Claude Code、Codex、opencode 等编码 agent 的本地代码搜索工具，提供 search、grep、find、semantic、trace、read 六个工具。首次 init 建立索引后由守护进程随代码编辑增量更新；模型在设备本地运行，声明无 API key、无云依赖。通过 npm 全局安装，要求 Node.js 22+；可注册 MCP 服务器（8 个工具），并向各 agent 写入指令文件与规则。README 含四类基准测试与竞品对比章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个检索工具与可选 MCP 服务器（8 工具/2 资源/2 prompts）
- 一次建索引后随编辑增量更新（reconcile 守护进程）
- 本地运行：模型存于 ~/.cache，支持 Metal/CUDA/CoreML 后端
- 为 Claude Code/Codex/opencode 写入 agent 配置与规则文件

## 适用场景

- 给编码 agent 替换默认 grep+Read 检索流程
- 大仓库的语义搜索与符号级 repo map 生成
- 通过 MCP 在任意客户端接入本地代码检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: sweet-search — local code search for AI coding agents
> L5: Six fast, purpose-built tools made for *Claude Code*, *Codex* & friends 👀
> L76: - **Requires:** Node.js 22+

## 星数曲线

```mermaid
xychart-beta
    title "mrsladoje/sweet-search 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-12-13", "2026-12-17"]
    y-axis "stars" 115 --> 128
    line [116, 119, 120, 121, 127, 127]
```

2026-11-10 116 → 2026-12-17 127（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1405b13e1ef8` · [字段定义](../../DATASET.md)*
