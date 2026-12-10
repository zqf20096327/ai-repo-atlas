# fitchmultz/pi-posthorse

⭐ 298 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/fitchmultz/pi-posthorse) · 个人维护

**为 Pi 编码 agent 提供无摘要的上下文滚动续接**

一个 Pi 编码 agent 的扩展包，在长任务上下文窗口将满时滚动到新窗口，不做模型自动生成的工作摘要，改为通过任务笔记与有界恢复记录延续任务状态。向模型提供 new_context、get_context_remaining、notes、history 四个工具，支持检索历史会话（含图片）。依赖官方 Pi 1.0+ 或 fitchmultz/pi fork，需先更新 Pi 再通过 pi install 安装。无独立设置，复用 Pi 的 compaction 配置；过量输入或截断响应仍可能先到达 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无自动摘要的上下文滚动：保留近期消息尾部加有界恢复记录
- notes/history 工具支持笔记的读写搜索与跨会话历史检索
- fitchmultz/pi 上 Claude 模型额外写入一行指向任务笔记的记录
- 本地运行无网络请求，笔记为 .pi/notes/ 下的明文文件

## 适用场景

- 长编码任务中让 agent 在多个上下文窗口间延续工作
- 避免自动摘要丢失细节，用笔记与历史检索恢复任务状态
- 一次会话试用：pi -e npm:pi-posthorse 临时加载扩展

## 场景标签

`编码 Agent` `知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Posthorse
> L3: Posthorse starts fresh context windows for long Pi tasks without an automatic model-generated summary of the work. O
> L14: pi install npm:pi-posthorse

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-posthorse 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10"]
    y-axis "stars" 286 --> 299
    line [288, 287, 288, 289, 288, 289, 295, 297, 298, 298]
```

2026-11-11 288 → 2026-12-10 298（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a32c227371e1` · [字段定义](../../DATASET.md)*
