# ensignalp/kota

⭐ 91 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ensignalp/kota) · 个人维护

**在 GNOME 顶栏显示各 AI 服务用量限额与成本的桌面工具**

面向 Linux/Windows 桌面用户，监控 Claude、Codex、Gemini、Copilot、Z.ai 及多家 API 服务商的用量与余额：在 GNOME 顶栏、Quick Settings 或系统托盘显示百分比、环形指示、重置倒计时与花费速率，并提供 token/成本图表、多账户切换、运行中 AI agent 会话树及阈值通知。架构为 Rust 编写的 kota daemon（经 D-Bus 服务于 GNOME 扩展与 CLI/Waybar），凭据存于 GNOME Keyring/Windows 凭据管理器；静态二进制安装无需编译，非 GNOME 桌面可用 CLI 与托盘模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude/Codex CLI 登录自动发现，零配置读取本地凭据文件
- 提供 24 小时/7 天/30 天的 token 与成本 spline+面积图及 API 等价成本估算
- 显示正在运行的 AI agent（项目、内存、端口，可停止）
- 支持多账户配置切换与 30 余种货币的成本显示

## 适用场景

- 在 GNOME 顶栏实时查看 Claude/Codex 订阅限额百分比与重置时间
- 监控多家 API 服务商余额并接收额度耗尽通知
- 查看本地 Claude Code/Codex 会话的 token 消耗与成本估算
- 在 Waybar 或状态栏中集成 AI 用量显示

## 场景标签

 · 领域:开发者工具/桌面监控

## 证据(README 行号)

> L3: AI hizmetlerinin kullanım limitlerini GNOME üst panelinde gösterir: orijinal
> L114:  Claude API ─┐                         ┌─ GNOME eklentisi (panel + menü)
> L127: - `gnome-extension/kota@ensignalp`: GNOME 48–51 eklentisi. **Binary içermez**;

## 星数曲线

```mermaid
xychart-beta
    title "ensignalp/kota 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 87 --> 92
    line [88, 89, 90, 91, 91]
```

2026-11-27 88 → 2026-12-26 91（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3f3c90694455` · [字段定义](../../DATASET.md)*
