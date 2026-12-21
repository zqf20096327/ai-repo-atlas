# nikolai-vysotskyi/trace-mcp

⭐ 210 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nikolai-vysotskyi/trace-mcp) · [官网](https://trace-mcp.com) · 个人维护

**为 AI 编码代理提供代码索引的 MCP 服务器，减少重复读取**

trace-mcp 对代码库一次性构建跨语言依赖图（91 个框架集成、81 种语言、182 个工具），通过 MCP 提供给 Claude Code、Cursor 等 AI 编码代理，代理以预计算结构替代反复读取文件。README 称在 60 个开源 PR 上评审输入 token 从 13,595 降至 3,291。同一引擎也可索引 Obsidian/Logseq/纯 MD 知识库。提供 npm CLI 与可选 Electron 桌面应用（GPU 图浏览器），代码保持本地，MIT 许可。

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

- 通过 MCP 向 AI 编码代理提供框架感知的代码依赖图
- 182 个工具：变更影响、决策记忆、跨会话检索、请求流追踪等
- 同一引擎可索引 Obsidian/Logseq/纯 MD 知识库并纳入同一图
- 可选 Electron 桌面应用含 GPU 图形浏览器与一键接入 20+ MCP 客户端

## 适用场景

- 降低 AI 编码代理长会话中的 token 消耗与延迟
- 评审 PR 前获取变更影响范围与相关架构决策
- 让代理直接解析框架关联（如 Laravel 控制器到 Vue 页面）
- 将代码与 markdown 笔记库统一索引进一张图供代理查询

## 场景标签

`编码 Agent` `知识图谱` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L1: trace-mcp indexes what your agent keeps re-reading, and serves the answer instead. Context to review one pull reques
> L17: npm install -g trace-mcp   # MCP server, no app
> L81: trace-mcp builds a **cross-language dependency graph** from your source code and exposes it through the Model Conte

## 星数曲线

```mermaid
xychart-beta
    title "nikolai-vysotskyi/trace-mcp 星数(近 6 点)"
    x-axis ["2026-11-14", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-21"]
    y-axis "stars" 203 --> 211
    line [204, 206, 205, 209, 210, 210]
```

2026-11-14 204 → 2026-12-21 210（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `229ca6e708ad` · [字段定义](../../DATASET.md)*
