# DanielStrandt/FewerOC

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/DanielStrandt/FewerOC) · 个人维护

**OpenCode 插件：裁剪冗余旧工具输出以减少 token 消耗**

OpenCode 的 token 经济插件：在每次模型请求前，用确定性本地路由器把旧的已完成工具结果替换为更小的视图（折叠日志、声明骨架、JSON 压缩、去重），经全请求复核门确认更小后才提交，不改持久化历史；带 fw_ 句柄的省略视图可通过 feweroc_expand 恢复原文。自动优化不做辅助模型调用、不联网。安装一条命令、零配置，仅验证于 OpenCode v2.5.1 / Windows 11 / DeepInfra 两个模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性本地路由 + 全请求 admission gate，估算更小才提交
- 带 fw_ 句柄的省略视图可经 feweroc_expand 恢复原文（单范围 16,000 字符上限，最多 8 个范围）
- 自动优化无辅助模型调用、插件自身不发起网络调用
- 发布 2,240 次episode的实测矩阵与可复现 fixture/replay 工具

## 适用场景

- 长会话编码任务中减少重复发送旧工具输出的 token 开销
- 通过 /feweroc-status 查看本地估算的节省量
- 在不改动 OpenCode 历史记录的前提下压缩请求上下文

## 场景标签

 · 领域:开发者工具/AI 编码助手生态

## 证据(README 行号)

> L1: # FewerOC — Spend fewer tokens. Get more out of OpenCode.
> L5: **FewerOC trims redundant old tool output from each OpenCode request — logs,
> L65: On every model request, a deterministic local router proposes smaller views of

## 星数曲线

```mermaid
xychart-beta
    title "DanielStrandt/FewerOC 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1c949eaba849` · [字段定义](../../DATASET.md)*
