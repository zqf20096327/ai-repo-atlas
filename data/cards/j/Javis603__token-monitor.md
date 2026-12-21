# Javis603/token-monitor

⭐ 4,792 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**本地优先的多设备同步桌面应用：汇总 56+ AI 编码工具的 token 用量与限额**

读取本机上各 AI 编码工具的本地日志与会话文件，聚合展示 token 用量、成本、账户限额与会话明细，按工具/设备/模型/项目分组，并通过 hub（内置、Node CLI 或 Cloudflare Worker）以 Server-Sent Events 在多设备间同步。单设备使用无需服务器，提示词与源码内容不上传；支持 macOS 刘海面板、菜单栏、屏幕边缘停靠、浮动气泡与原生小组件等多种展示位，并提供导出 CSV/JSON 与实验性插件 API。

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

- 读取 56+ AI 编码工具的本地日志，实时展示用量、限额与 tok/s
- 多设备实时同步：in-widget hub / Node CLI hub / Cloudflare Worker 三种后端
- 成本按多币种显示，汇率每日自动更新并可手动覆盖
- 删除会话的用量可在本地归档保留，支持 CSV/JSON 导出

## 适用场景

- 在多台机器上统一查看各 AI 编码工具的 token 消耗与成本
- 监控 Claude Code、Codex 等工具的账户限额与重置时间
- 跟踪多个订阅计划的花费与续费时间线
- 把用量数据导出到 Grafana/Obsidian 做进一步分析

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L21: A desktop app that shows live token usage and AI Tool Limits across 57+ AI coding tools — Claude Code, Codex, Curso
> L128: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L173: - **Local-first** — no servers needed for single-device use

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3684 --> 4892
    line [3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408, 4543, 4676, 4750, 4792]
```

2026-11-22 3,784 → 2026-12-21 4,792（+1,008）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e199a7afcccd` · [字段定义](../../DATASET.md)*
