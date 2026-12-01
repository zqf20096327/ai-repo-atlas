# Javis603/token-monitor

⭐ 3,988 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**本地优先桌面挂件：统一监控 56+ AI 编码工具的 token 用量与限额**

一个桌面应用，读取本机上各 AI 编码工具（Claude Code、Codex、Cursor 等 56+ 个）的本地日志与会话文件，汇总展示 token 用量、生成速率、缓存命中、费用（多币种）与账户限额窗口，支持按工具/设备/模型/会话/项目细分。单设备无需服务器即可运行；多设备通过自建 hub（Node CLI、Cloudflare Worker 或 iCloud Drive）以 SSE 同步。提供 notch 面板、菜单栏、屏幕边缘停靠、浮动气泡、原生 macOS 挂件等多种展示形态；支持无桌面环境的 headless agent 与 iOS 挂件，插件机制标注为实验性且未沙箱化。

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

- 读取 56+ AI 编码工具的本地日志/数据库，展示 token、费用与限额
- 实时多设备同步（SSE hub / iCloud / 自托管后端）
- 多种桌面形态：notch 面板、菜单栏、Edge Dock、浮动气泡、macOS 原生挂件
- 用量数据导出为 CSV + JSON；本机隐私优先，提示词与源码不上传

## 适用场景

- 在多台设备上汇总查看各 AI 编码工具的 token 消耗与费用
- 监控 Claude Code / Codex 等账户的限额窗口与重置时间
- 按项目或模型分析使用趋势并导出数据到 Grafana/Obsidian

## 场景标签

 · 领域:开发工具/AI 工具用量监控

## 证据(README 行号)

> L20: A desktop app that shows live token usage and AI Tool Limits across 56+ AI coding tools — Claude Code, Codex, Curso
> L113: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L159: - **Self-hosted sync backend** — in-widget hub, Node CLI hub, or Cloudflare Worker

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 3257 --> 4054
    line [3427, 3450, 3468, 3482, 3497, 3323, 3592, 3626, 3645, 3668, 3682, 3695, 3701, 3712, 3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 3988]
```

2026-10-29 3,427 → 2026-12-01 3,988（+561）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0c1cee6adc9c` · [字段定义](../../DATASET.md)*
