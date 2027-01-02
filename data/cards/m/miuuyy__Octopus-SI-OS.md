# miuuyy/Octopus-SI-OS

⭐ 1,687 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/miuuyy/Octopus-SI-OS) · [官网](octopus-os.si) · 个人维护 · 中文 README

**面向持久自主 agent 工作的自演化操作系统（研究预览）**

基于操作系统原理构建的 agent 执行环境：目标、权限、运行、工具、上下文与外部事件均为持久化记录，由小型 Rust 内核生成授权（grant）、裁定 artifact 移动并写入 append-only 账本。提供桌面客户端（Home/Projects/Agents/Tasks）与终端客户端，支持文本与语音交互，通过 JSON 接口文件夹挂载 provider、通道、传感器、工具间与 worker；agent 可在策略下自行创建目标、添加工具与环境（自演化）。定位为长时程开放式自主的研究预览，不面向常规编码任务。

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

- Rust 内核在模型外部计算并强制执行授权，append-only 移动账本记录越界（含拒绝）
- 自演化机制：agent 可创建/修订目标、添加工具接口并跨任务持久化
- Agent 即两个 JSON 文件，扩展一律通过接口文件夹完成，不触碰内核
- 桌面客户端支持语音、实时 widget 与手势控制（beta）

## 适用场景

- 让 agent 在数小时到数天的时间尺度上组织自己的目标、触发器与运行
- 按项目隔离权限地管理多个持久化 agent 任务
- 通过 JSON 文件夹为系统接入新模型提供方、工具与校验器

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: Octopus is an operating system for persistent agent work. Goals, permissions,
> L33: **Self-evolution** means shaping the conditions of future work. Under policy, an
> L50: > Active experiments focus there while the runtime stays provider-agnostic, with

## 星数曲线

```mermaid
xychart-beta
    title "miuuyy/Octopus-SI-OS 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 889 --> 1759
    line [961, 963, 965, 972, 1128, 1377, 1394, 1399, 1401, 1452, 1504, 1536, 1545, 1559, 1570, 1601, 1617, 1634, 1652, 1660, 1663, 1670, 1674, 1682, 1687, 1687]
```

2026-12-04 961 → 2027-01-02 1,687（+726）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `59652ba16b3a` · [字段定义](../../DATASET.md)*
