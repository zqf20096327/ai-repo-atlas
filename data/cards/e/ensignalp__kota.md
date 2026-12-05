# ensignalp/kota

⭐ 89 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ensignalp/kota) · 个人维护 · 中文 README

**在 GNOME 顶栏显示各 AI 服务用量限额的监控扩展**

由 Rust 核心守护进程（kota-core，D-Bus 通信）与 GNOME Shell 48–50 扩展组成的用量监控工具：读取 Claude/Codex 本地登录文件或各服务商 API 密钥，在 GNOME 顶栏以 logo+百分比显示计划限额、余额与本月支出，提供 24 小时/7 天/30 天用量图表、API 等价成本估算、消耗速率、额度耗尽预警与多账户切换。凭据存于 GNOME Keyring，token 不写日志不上传。另有 Windows 10/11 任务栏版本（Tauri）、CLI、Waybar 模块与托盘图标形态。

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

- 支持 Claude、Codex、Gemini、Copilot、OpenRouter、DeepSeek、Kimi、SiliconFlow 等服务商的限额/余额显示
- 零配置自动发现 ~/.claude、~/.codex 本地登录凭据，密钥存于 GNOME Keyring
- 24h/7d/30d 用量图表、API 等价成本估算与消耗速率统计
- 同一核心提供 GNOME 扩展、Windows 任务栏、CLI、Waybar、托盘多种形态

## 适用场景

- 同时使用多个 AI 订阅时在面板监控各账户限额与重置时间
- 通过本地 token 日志估算 API 等价成本
- 额度将耗尽前收到预警通知
- 在多个 API 账户配置之间切换

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: AI hizmetlerinin kullanım limitlerini GNOME üst panelinde gösterir: orijinal
> L110:  Claude API ─┐                         ┌─ GNOME eklentisi (panel + menü)
> L117: - `crates/kota-core`: platformdan bağımsız çekirdek (D-Bus/GNOME bağımlılığı yok,

## 星数曲线

```mermaid
xychart-beta
    title "ensignalp/kota 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-28", "2026-12-05"]
    y-axis "stars" 22 --> 95
    line [28, 83, 84, 87, 88, 89, 89]
```

2026-11-08 28 → 2026-12-05 89（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `639a56c72826` · [字段定义](../../DATASET.md)*
