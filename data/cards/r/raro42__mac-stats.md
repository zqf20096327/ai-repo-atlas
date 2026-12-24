# raro42/mac-stats

⭐ 20 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/raro42/mac-stats) · [官网](https://github.com/raro42/mac-stats/blob/main/docs/GETTING_STARTED.md) · 个人维护

**Apple Silicon 菜单栏系统监控器，可选本地 AI 代理**

Rust + Tauri 编写的 macOS 菜单栏监控应用，仅支持 Apple Silicon（arm64），本地优先、无云端遥测。核心功能包括菜单栏 CPU/SSD/温度指标、玻璃窗口与九套主题、进程列表、网站监控和磁盘清理（按范围预览、默认软删除到废纸篓）。可选的本地 AI 代理（默认关闭）通过 Ollama 提供本地聊天，并支持 Discord 机器人、任务调度、MCP 与 Agent Ops。应用未做公证，安装后需手动清除 Gatekeeper 隔离。提供安装脚本、Homebrew cask、DMG 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单栏 CPU/GPU/RAM/SSD 与温度指标，约 0.5% 空闲 CPU 占用
- 磁盘清理面板：范围化预览回收空间，默认软删除到废纸篓，支持定时自动运行
- 可选本地 Ollama 聊天与 Discord 机器人、调度、MCP、Agent Ops（默认关闭）
- 本地优先，无云端遥测，数据保存在 ~/.mac-stats/

## 适用场景

- 在 Apple Silicon Mac 的菜单栏随时查看 CPU、磁盘与温度
- 定期清理可回收磁盘空间且默认先移入废纸篓
- 用本地 LLM 对话查询本机运行状态（如 CPU 温度）
- 监控多个网站并在宕机时于菜单栏显示提示

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: **Free MIT · local-first · no cloud telemetry.** Core glanceable metrics in the menu bar; optional Ollama / Discord
> L24: Two products in one binary — pick your path:

## 星数曲线

```mermaid
xychart-beta
    title "raro42/mac-stats 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-25 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60ccb4f855c2` · [字段定义](../../DATASET.md)*
