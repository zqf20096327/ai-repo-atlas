# Maciek-roboblog/Claude-Code-Usage-Monitor

⭐ 8,836 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor) · 个人维护

**终端里的 Claude Code 用量实时监控与预测工具**

面向 Claude Code 用户的本地用量监控终端工具：结合 Rich 实时界面与官方 statusline 的 rate_limits 数据，追踪 token、消息数与费用三项指标，支持按 Pro/Max5/Max20/Custom 计划设置限额，基于最近 192 小时会话做 P90 自动限额检测与预测告警。提供 --once/--compact/--write-state 的机器可读快照协议与退出码，可选本地用量仓库持久化历史记录以越过 Claude 30 天清理。通过 uv/pip/pipx 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 statusline rate_limits 信任层，过期回退到带来源标签的本地估算
- --once/--compact/--write-state 统一版本化快照协议与自动化退出码
- opt-in 本地用量仓库，按项目/模型/天维度持久化历史
- custom 计划基于 192 小时会话的 P90 自动限额检测

## 适用场景

- 实时查看 5 小时会话窗口内的 token 与费用消耗进度
- 接近限额或触发限额时收到预测与告警
- 为 GUI、状态栏等外部工具输出 JSON 用量快照
- 长期留存用量历史并导出 CSV/JSON 报告

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: A privacy-first Claude Usage-Ops companion for Claude Code. It combines a Rich live terminal monitor with official s
> L21: - **🔎 Official-limit trust layer** - `--statusline` captures Claude Code's official `rate_limits`; stale or expired
> L28: - **🧰 External companion boundary** - GUIs, trays, provider adapters, and status bars should consume `--write-state

## 星数曲线

```mermaid
xychart-beta
    title "Maciek-roboblog/Claude-Code-Usage-Monitor 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8813 --> 8839
    line [8815, 8817, 8818, 8819, 8818, 8821, 8822, 8826, 8825, 8829, 8830, 8836, 8834, 8836, 8837, 8834, 8835, 8834, 8836, 8835, 8836, 8834, 8836, 8836]
```

2026-11-24 8,815 → 2026-12-23 8,836（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7017d8e0d8e7` · [字段定义](../../DATASET.md)*
