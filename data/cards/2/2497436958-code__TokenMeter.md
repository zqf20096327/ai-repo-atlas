# 2497436958-code/TokenMeter

⭐ 3 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/2497436958-code/TokenMeter) · 个人维护 · 中文 README

**本地优先的跨设备 AI Token 用量与成本统计桌面应用**

Electron 桌面应用，自动扫描本机 AI 编程工具日志（Claude Code、Codex CLI、Gemini CLI、OpenCode、Cline/Roo Code、Cursor 等），汇总 Input/Output/Cache 各类 Token 消耗，并按内置官方 API 费率估算成本。主设备内嵌 Node SQLite 服务端，其他设备运行轻量 CLI 采集器经局域网按 eventId 幂等增量上报；提供日历热力图、趋势图与设备/模型/工具多维筛选，中英双语界面，数据全部本地存储，无外部数据库依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动扫描本机多种 AI 工具日志并常驻系统托盘运行
- 多设备局域网聚合，基于 eventId 幂等去重
- 区分 Input/Output/Cache Read/Cache Write 与缓存命中率，按官方费率估算成本
- 基于 node:sqlite 单文件持久化，零外部数据库依赖

## 适用场景

- 在一台主设备统一查看多台电脑和服务器的 AI 工具用量
- 统计团队个人使用 Claude Code / Codex 等 CLI 的 Token 花费
- 在 NAS/VPS 上以无头服务端模式集中收集用量数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: **TokenMeter** 是一个本地优先（Local-First）的开源跨设备 AI Token 用量聚合桌面应用。它帮助你在一台主设备上统一查看你在多台电脑与服务器（Windows / macOS / Linux）上使用各类
> L96: |工具|默认日志路径|统计说明|
> L16: - **细粒度 Token 与成本统计**：完整区分 `Input`、`Output`、`Cache Read`、`Cache Write` 与缓存命中率；内置主流模型官方 API 费率估算总成本；自动合并同模型大小写及不同思考强

## 星数曲线

```mermaid
xychart-beta
    title "2497436958-code/TokenMeter 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3d086048ba3b` · [字段定义](../../DATASET.md)*
