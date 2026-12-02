# danieltamas/axon

⭐ 49 · Rust · MIT · 推送 2026-11-02 · [GitHub](https://github.com/danieltamas/axon) · 个人维护

**为本地 AI 编码 agent 提供互连与用量/成本观测面板**

Axon 以单一二进制通过各 harness 自身的 hooks 接入，读取 Claude Code、Codex、OpenCode、Hermes 已写入的日志，把本机所有 agent 会话呈现在同一看板上，按项目分组显示状态。提供跨 agent 消息传递（提问/回答/认领文件/认领任务）、按模型/agent/harness/仓库的实时成本统计、80% 预算警告与 100% 停止闸门、哈希链审计日志。支持与队友的 Axon 配对，经 QUIC 端到端加密共享项目。完全本地运行，无 CDN、账号与遥测；跨机功能默认关闭。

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

- 通过 harness 原生 hooks 自动接入，无需改动工作流
- 跨 harness 的 agent 消息总线与文件/任务认领机制
- 按模型、agent、harness、仓库的实时成本统计与预算闸门
- 100% 本地运行，loopback 访问、无遥测、配置自动备份可逐字节还原

## 适用场景

- 在同一看板查看本机多个编码 agent 的状态与产出
- 给不同 agent 设置预算并在超限时自动停止
- 与队友配对后让双方的 agent 在共享项目上协作
- 让不同厂商的 agent 互相 review 代码变更

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: **Axon lets Claude Code, Codex, OpenCode and Hermes see and talk to each other, and shows you
> L45:  Every token priced. Cost by model, agent, harness and repository, live. Budgets per agent or tree: a warning at 80

## 星数曲线

```mermaid
xychart-beta
    title "danieltamas/axon 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 47 --> 50
    line [48, 49, 48, 49, 49]
```

2026-10-30 48 → 2026-12-02 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0e8c340721d9` · [字段定义](../../DATASET.md)*
