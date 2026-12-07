# saksham10arora-dotcom/everything-claude-codex

⭐ 136 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/saksham10arora-dotcom/everything-claude-codex) · 个人维护

**让 Claude Code 与 Codex 共享记忆与消息的配置框架**

为一套开发环境安装 20 个 skills、21 个 hooks、三路搜索（ChromaDB 语义、LightRAG 图、CLIP 图像）与 agent-sync 组件，使两个 agent 互见对方最新消息并读写同一组记忆文件。含 doctor 自检、危险命令守卫、测试先行的 done 拦截与 MCP 健康检查，另可经私有 GitHub 仓库在手机端继续工作。通过 git clone 加 install.sh 安装，需 Python 3.9+，README 称仅在 macOS 与 Linux 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent-sync 使两 agent 互见最新消息并可互发邮件
- 三路 vault 搜索：语义、知识图谱、CLIP 图像
- 16+ 项 doctor 自检与危险命令守卫
- duo 命令让两 agent 在同一分支协作构建

## 适用场景

- 在 Claude Code 与 Codex 间接力任务而不重复解释
- 手机上向笔记库口述想法，回到笔记本自动归档
- agent 声称完成前自动跑测试，失败即打回

## 场景标签

`Agent 记忆` `编码 Agent` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Claude Code and Codex, working as one team.** Two agents from two different labs share one memory and see each ot
> L29: |Hooks|**21**|Memory loading, tests before "done", a health check at every session start, a working danger guard, M

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/everything-claude-codex 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 15 --> 147
    line [26, 76, 80, 83, 89, 90, 92, 96, 97, 99, 102, 103, 101, 103, 110, 112, 119, 118, 119, 123, 124, 128, 129, 136, 136]
```

2026-11-02 26 → 2026-12-07 136（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `95333c75b76e` · [字段定义](../../DATASET.md)*
