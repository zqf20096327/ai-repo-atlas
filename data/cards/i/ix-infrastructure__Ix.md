# ix-infrastructure/Ix

⭐ 1,371 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ix-infrastructure/Ix) · [官网](https://ix-infra.com/) · 组织维护

**代码库系统图构建与查询 CLI：供人类与 AI 编码代理读取代码结构**

Ix 用 tree-sitter 将仓库解析为包含符号、调用、导入关系的持久图，本地以 Docker 后端（ArangoDB + memory 层）存储。用户通过 CLI（ix map/explain/trace/impact 等）、MCP 服务器和 Compass 可视化工具读取图结构，代理以有界结构切片替代整文件输入。`ix mcp install` 可检测并注册 Claude Code、Codex、Cursor 等客户端，另提供按 Claude Code skill 格式的 agent 技能安装器。支持 27 种语言符号提取，提供 macOS/Linux/Windows 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 tree-sitter 将仓库解析为持久符号/调用/导入图，本地存储跨会话保留
- stdio MCP 服务器 + 自动检测注册 7 种 AI 客户端（Claude Code、Codex、Cursor 等）
- 27 种语言符号提取，含 CUDA 与配置/数据格式解析
- 查询输出支持 text/json/llm 三种格式，llm 格式为 token 最小化输出

## 适用场景

- 让编码代理通过 MCP 查询代码结构而非反复搜索文件
- 追溯某个符号的调用链与修改影响范围
- 多会话间保持代码库架构记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L65: `ix map` parses your repository with tree-sitter, extracts symbols, calls and
> L86: Ix ships a stdio MCP server, so any MCP-capable client can use the same graph tools.

## 星数曲线

```mermaid
xychart-beta
    title "ix-infrastructure/Ix 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1337 --> 1374
    line [1340, 1345, 1347, 1349, 1353, 1356, 1357, 1358, 1360, 1363, 1364, 1365, 1366, 1367, 1368, 1369, 1371]
```

2026-12-02 1,340 → 2026-12-31 1,371（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `03c4af9ee319` · [字段定义](../../DATASET.md)*
