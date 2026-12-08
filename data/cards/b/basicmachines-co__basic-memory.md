# basicmachines-co/basic-memory

⭐ 4,859 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/basicmachines-co/basic-memory) · [官网](https://basicmemory.com) · 组织维护

**本地 Markdown 知识图谱 MCP 服务：让 AI 客户端长期记住项目上下文**

以本地 Markdown 文件为存储的知识图谱服务，通过 MCP 协议接入 Claude Desktop、Claude Code、Codex、Cursor、VS Code、ChatGPT 等 AI 客户端，AI 与人类可读写同一批笔记；观察记录与 wikilink 组成图谱，支持语义检索与可选 cross-encoder 重排（默认本地 FastEmbed，可切换 LiteLLM/cohere）。本地版 AGPL-3.0 免费且可离线，另有按订阅计费的云版提供多设备同步、快照备份与团队协作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务端：任何支持 MCP 的 AI 客户端均可接入
- 知识以本地纯 Markdown 存储，AI 与人双向读写并同步
- 语义检索支持可选 cross-encoder 重排（FastEmbed/LiteLLM）
- 附带 Claude Code 插件、共享 skills 及 Hermes/OpenClaw 插件包

## 适用场景

- 让 AI 编码助手跨会话记住项目决策与工作日志
- 在 Obsidian 中直接查看和编辑 AI 写入的笔记
- 团队共享一个知识库供成员及其 AI 助手共同读写

## 场景标签

`知识库管理` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L28: anything that speaks MCP. Your knowledge
> L37: - **MCP-native.** Works with every major AI client and IDE.

## 星数曲线

```mermaid
xychart-beta
    title "basicmachines-co/basic-memory 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4502 --> 4891
    line [4534, 4547, 4553, 4561, 4569, 4573, 4586, 4603, 4612, 4625, 4635, 4647, 4659, 4674, 4691, 4712, 4718, 4736, 4751, 4764, 4789, 4813, 4826, 4837, 4852, 4859, 4859]
```

2026-11-08 4,534 → 2026-12-08 4,859（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `205bb1dee8a6` · [字段定义](../../DATASET.md)*
