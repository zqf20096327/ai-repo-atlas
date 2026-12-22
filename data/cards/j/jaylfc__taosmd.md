# jaylfc/taosmd

⭐ 88 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地优先离线 AI 记忆系统：零丢失归档+可验证检索**

taOSmd 是框架无关的本地优先 AI 记忆系统：所有对话先写入只增不改的逐字归档，知识图谱与混合检索层派生自归档且不覆盖原文；内置验证器核对每条抽取事实与其来源，不支持的事实被排除在召回之外，官方自测不支持率达 18.8%。面向在 8GB+ RAM 的树莓派、迷你主机、笔记本等低配设备上离线或气隙运行 agent 的用户，通过 pip、安装脚本或让 agent 代装；提供 MCP 服务器与多 agent 按 agent 名隔离的共享存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- append-only 零丢失归档：源文本永不覆盖删除，摘要仅叠加其上
- 验证器逐条核对抽取事实与原文，不可支持的事实不计入召回
- 在 8GB+ RAM 设备离线运行（Pi 4B、Intel 迷你主机、Mac mini 等），零云端依赖与 API key
- 提供 agent 代装提示词流程、MCP 服务器与多 agent 按 agent 标签隔离

## 适用场景

- 在树莓派或迷你主机上为编码 agent 提供持久记忆
- 合规或气隙环境，不能把对话转发给第三方 API
- 多个 agent 共享一套记忆服务且各自索引隔离

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L9: Most memory systems pull facts out of your conversations and throw the source away. So when a fact is wrong, nothing
> L61: > **Install:** `pip install taosmd` (add the MCP server with `pip install "taosmd[mcp]"`). For a source install ins

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-22"]
    y-axis "stars" 83 --> 89
    line [84, 85, 86, 87, 88, 88]
```

2026-11-23 84 → 2026-12-22 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4685934aca88` · [字段定义](../../DATASET.md)*
