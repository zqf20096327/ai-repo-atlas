# augmentation-ai/augmem

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/augmentation-ai/augmem) · [官网](https://augmentationai.com) · 组织维护

**给 AI 助手提供本地化持久记忆的 Rust 引擎，支持 MCP 与混合检索**

以 Rust 编写的本地优先记忆引擎：为多个 AI 助手/MCP 客户端提供同一份本地存储，支持 BM25 与向量混合检索、命名空间、决策台账与置顶规则等治理机制，存储与检索路径无需调用生成模型。提供 MCP stdio 服务器、Python 客户端、22 个确定性脚本化工具与 13 个 agent playbook，可索引 Git/GitHub 仓库文档与技能。Linux 提供预编译发布包，也可从源码构建；托管版多租户同步等功能与开源包分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 关键词与向量混合检索，存储/检索路径零生成模型调用
- MCP stdio 服务器（15 个内置工具）+ Python 客户端 + CLI
- Git/GitHub 仓库 wiki/技能/git log 零 LLM 索引入记忆
- 决策冲突防护、置顶规则、7 项不变量健康检查等治理层

## 适用场景

- 让多个编辑器/CLI 助手共享同一份项目决策记忆
- 跨会话保存并检索偏好、订单等长期信息
- 把仓库文档与技能 playbook 索引给 agent 使用
- 在本地复现 LongMemEval-S 检索基准

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **One memory for the assistants you already use.** Save a decision once. Search it from Python, your editor or a ne
> L61: > **Designed to pair with an agent IDE:** `augmem` is the standalone memory engine and zero-LLM operating layer - p
> L115: This repository is the **complete local memory engine and zero-LLM self-maintaining operating layer**: the native 

## 星数曲线

```mermaid
xychart-beta
    title "augmentation-ai/augmem 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7b2d81da3937` · [字段定义](../../DATASET.md)*
