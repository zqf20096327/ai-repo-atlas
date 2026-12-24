# nikolai-vysotskyi/trace-mcp

⭐ 211 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nikolai-vysotskyi/trace-mcp) · [官网](https://trace-mcp.com) · 个人维护

**为 AI 编码代理提供框架感知代码索引的 MCP 服务器，降低 token 消耗**

trace-mcp 对代码库一次性构建跨语言依赖图并通过 Model Context Protocol 提供给代理，提供 get_change_impact、plan_turn、search_sessions 等 182 个工具，覆盖 81 种语言与 91 个框架集成，同一引擎也可索引 Obsidian/Logseq/Markdown 笔记库。README 报告在 6 个第三方开源仓库 60 个已合并 PR 上复核 PR 的输入 token 中位数由 13,595 降至 1,732，并给出盲评质量对照与预注册方法。提供 npm CLI、macOS .dmg 与 Windows .exe 安装包及可选 Electron 桌面应用（GPU 图浏览器），代码保留在本地，MIT 许可。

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

- 182 个工具通过 MCP 提供，覆盖 81 种语言、91 个框架集成
- 框架感知边：连接 PHP 控制器与 Vue 组件、DI 依赖、迁移表
- 代码关联的决策记忆与跨会话检索（FTS5 搜索历史会话）
- 同一索引可服务代码库与 Markdown 知识库（wikilink/标签/嵌入为图边）

## 适用场景

- 让代理回答'改这个模型会影响什么'而无需反复重读文件
- 降低长会话中的 token 成本与延迟
- 在桌面端以 GPU 图浏览器查看依赖图与热点
- 把 Obsidian/Logseq 笔记库与代码纳入同一图检索

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L1: trace-mcp indexes what your agent keeps re-reading, and serves the answer instead. Context to review one pull reques
> L36: trace-mcp builds a framework-aware graph of your codebase **once**, then serves it through MCP so the agent reasons
> L81: trace-mcp builds a **cross-language dependency graph** from your source code and exposes it through the Model Conte

## 星数曲线

```mermaid
xychart-beta
    title "nikolai-vysotskyi/trace-mcp 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 203 --> 212
    line [204, 206, 205, 209, 210, 211, 211]
```

2026-11-17 204 → 2026-12-24 211（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1e79c0531516` · [字段定义](../../DATASET.md)*
