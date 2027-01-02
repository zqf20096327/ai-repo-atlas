# chipi/chemigram

⭐ 13 · Python · MIT · 推送 2026-05-24 · [GitHub](https://github.com/chipi/chemigram) · 个人维护

**面向摄影师：通过 Agent 与 MCP 驱动 darktable 编辑照片**

以 Python 包与 MCP 服务器形式提供的 Agent 驱动照片编辑工具：Agent 读取用户口味文件（taste.md）与图片笔记，通过 114 条命名词汇原语（.dtstyle）无头驱动 darktable 完成像素处理，管理遮罩、快照与内容寻址的编辑 DAG，会话上下文跨次累积。提供 MCP 会话模式与 28 个动词的 CLI 模式，所有工具调用记录为 JSONL 可审计。架构上不承担像素处理，darktable 为运行必需依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 通过 114 条词汇原语驱动 darktable，支持参数化与个人词汇扩展
- MCP 会话模式与镜像同套动词的 CLI 模式（v1.3.0+），后者无状态、可并行
- 照片编辑快照的内容寻址 DAG，支持分支与标签
- 会话结束提议更新口味文件，上下文跨会话累积

## 适用场景

- 与 Agent 对话式协作完成单张 RAW 照片调色
- 用 CLI 脚本或自定义 Agent 循环批量处理图片
- 按题材（电影感/人像/风光等）查找意图驱动的调色配方

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L12: A craft-research project for agent-driven photo editing. The agent reads
> L56: **chemigram does no photography.** It contributes orchestration:
> L115: For interactive editing through Claude Desktop, Claude Code, and other MCP clients.

## 星数曲线

```mermaid
xychart-beta
    title "chipi/chemigram 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-13 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `acc6044bc283` · [字段定义](../../DATASET.md)*
