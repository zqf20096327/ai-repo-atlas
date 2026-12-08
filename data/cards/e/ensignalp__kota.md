# ensignalp/kota

⭐ 89 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ensignalp/kota) · 个人维护

**GNOME 顶栏显示 Claude/Gemini/Copilot 等 AI 用量与限额**

Kota 是一个监控 AI 服务用量的桌面工具：通过 kota daemon（Rust）读取本地登录文件或 API 密钥，获取 Claude、Codex、Gemini、Copilot 等服务的计划限额、API 余额与本月支出，在 GNOME 顶栏、快速设置或 Windows 任务栏显示百分比、环形指示、重置时间与花费速度预估。提供 24 小时/7 天/30 天用量图表、按模型价格折算的 API 等效成本估算、多账户切换，以及正在运行的 AI agent 树（项目、内存、端口、停止）。支持 CLI JSON 输出与 Waybar 模块，不使用 GNOME 的版本可用 CLI 或托盘图标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地登录文件自动发现 Claude Code / Codex / Gemini CLI 登录（~/.claude、~/.codex）
- 在 GNOME 顶栏、快速设置、日期窗口、Waybar 与 Windows 任务栏多处显示用量
- 支持多账户配置切换，凭据存于 GNOME Keyring / Windows 凭据管理器
- 按本地日志 token 与模型列表价折算 API 等效成本，支持 30+ 货币

## 适用场景

- 在同一处查看各家 AI 订阅与 API 的剩余额度与重置时间
- 按日/周/月统计 token 与成本，比较上周用量
- 在 GNOME 非 Waybar 桌面用托盘图标监控 AI 限额

## 场景标签

 · 领域:开发者工具/桌面监控

## 证据(README 行号)

> L3: AI hizmetlerinin kullanım limitlerini GNOME üst panelinde gösterir: orijinal
> L107: ## Mimari
> L110:  Claude API ─┐                         ┌─ GNOME eklentisi (panel + menü)

## 星数曲线

```mermaid
xychart-beta
    title "ensignalp/kota 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-28", "2026-12-08"]
    y-axis "stars" 22 --> 95
    line [28, 83, 84, 87, 88, 89, 89]
```

2026-11-08 28 → 2026-12-08 89（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `36cb9c9c735c` · [字段定义](../../DATASET.md)*
