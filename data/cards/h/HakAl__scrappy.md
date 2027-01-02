# HakAl/scrappy

⭐ 14 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HakAl/scrappy) · [官网](https://pypi.org/project/scrappy-ai/) · 个人维护

**面向开发者的终端编码助手：本地代码索引+多 Provider 免费额度切换**

运行于终端的编码助手：通过本地语义索引实现上下文感知对话，/agent 模式执行编码任务并对文件写入与命令请求人工批准；请求在多个已配置 Provider 之间切换以在额度耗尽时继续可用。索引与检索在本地运行，嵌入模型（BGE-small）需从 Hugging Face 下载。配置至少一个 Provider API key 并联网使用，Git 用于基于检查点的撤销。MIT 许可，经 PyPI 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语义索引支撑的上下文感知对话与代码搜索
- 多 Provider 间 failover，额度耗尽时自动切换
- /agent 模式带文件写入与命令的人工批准，Git 检查点可回滚
- 会话持久化与撤销点管理（undo/undo-list/undo-gc）

## 适用场景

- 在终端内基于代码库上下文进行问答与编码任务
- 利用多家 Provider 的免费额度连续使用 AI 编码助手
- 通过批准与回滚机制安全地让 agent 修改代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Scrappy is a terminal coding assistant that combines local codebase search with multiple LLM providers. Its purpose 
> L15: - **Agent mode** - Use `/agent` for coding tasks with approval for file writes and commands.

## 星数曲线

```mermaid
xychart-beta
    title "HakAl/scrappy 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [14, 13, 14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e1880dbcf331` · [字段定义](../../DATASET.md)*
