# Javis603/token-monitor

⭐ 4,149 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**为多设备开发者提供 56+ AI 编码工具的本地令牌用量与成本监控桌面件**

本地优先的桌面应用，读取本机各 AI 编码工具的会话日志与数据库，汇总令牌用量、费用、限额与活动记录，按工具、设备、模型、会话或项目维度展示；通过 hub（内置、Node CLI 或 Cloudflare Worker）以 Server-Sent Events 在多设备间近实时同步，支持 macOS 刘海面板、菜单栏、屏幕边缘停靠、悬浮气泡与原生小组件等展示位。单设备使用无需服务器，prompt 与源码等内容不上传；插件系统为实验性且未沙盒化。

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

- 读取本地日志跟踪 56+ AI 编码工具的令牌用量，无需上传会话内容
- hub 方式多设备实时同步，另支持 iCloud 或自托管后端
- 限额检测覆盖 34+ 提供商的会话/日/周/计费窗口与余额类账户
- 支持 CSV/JSON 导出、订阅成本记录与插件扩展（实验性）

## 适用场景

- 在多台机器上汇总查看各 AI 编码工具的令牌消耗与费用
- 监控各账户的限额窗口与重置时间，管理多个 Codex 账户
- 把用量数据导出到电子表格、Obsidian 或 Grafana 分析
- 在服务器/SSH 主机上通过 headless agent 上报用量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L20: A desktop app that shows live token usage and AI Tool Limits across 56+ AI coding tools — Claude Code, Codex, Curso
> L113: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L157: - **Real-time multi-device sync** — hub-backed sync uses Server-Sent Events to push updates to other devices withi

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3241 --> 4231
    line [3323, 3592, 3626, 3645, 3668, 3682, 3695, 3701, 3712, 3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149]
```

2026-11-07 3,323 → 2026-12-07 4,149（+826）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `305b211e8265` · [字段定义](../../DATASET.md)*
