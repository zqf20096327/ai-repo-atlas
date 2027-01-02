# xiaobang1010/agy-auto-context

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/xiaobang1010/agy-auto-context) · 个人维护 · 中文 README

**Antigravity 插件：压缩上下文并报告缓存命中率与配额倍率**

面向 Antigravity App 的零依赖本地插件，解决长对话线程与缓存冷启动消耗 5 小时/每周配额的问题。核心机制：上下文超过热限（默认 300K）时在回合结束触发原生 /compact，闲置超过 45 分钟且上下文超过 100K 时执行零 token 的 @conversation 新会话交接并拼接历史链；面板实时显示基于会话日志计算的每步实际缓存命中率与含输出与压缩开销的全成本周配额倍率。按 (账户, 模型) 隔离追踪，支持 30 种语言；Windows 可选 UI Automation 助手，macOS/Linux 自动回退。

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

- 基于会话日志的每步实际缓存命中率与缓存重置告警
- 热限原生 /compact 与冷缓存零 token @conversation 交接
- 含输出与压缩开销的全成本周配额倍率统计
- 纯 Node.js ESM（>=20）、零依赖、100% 本地运行

## 适用场景

- 长时间使用 Antigravity 编码时降低周配额消耗
- 闲置后恢复会话时避免重新填充缓存
- 查看缓存命中率并调整压缩触发阈值

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Dynamic Context** is a zero-dependency, 100% local plugin for Antigravity App that prevents bloated threads and c
> L42: - **Per-`(account, model)` isolation, 30 languages, zero dependencies**: Tracks cache clocks independently per acco
> L53: Requires Antigravity App and `Node.js >= 20`:

## 星数曲线

```mermaid
xychart-beta
    title "xiaobang1010/agy-auto-context 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `312c30561040` · [字段定义](../../DATASET.md)*
