# alestanalves/TokenMeter

⭐ 11 · C · 推送 2026-06-30 · [GitHub](https://github.com/alestanalves/TokenMeter) · 个人维护

**用 ESP32 触摸屏实时显示 Claude Code 与 Codex 用量的本地仪表盘**

ESP32 固件 + 本地 Python HTTP 桥：ESP32 不直接调用厂商 API，而是由电脑上的桥服务读取本地数据源（Codex 的 state_5.sqlite、Claude Code 的本地会话历史与 statusLine 输出），通过 /api/codex、/api/claude 等端点供 ESP32 经 Wi-Fi 轮询并以 LVGL 渲染在 2.8 寸 TFT 触摸屏上。面向使用 Claude Code 与 Codex 的本地用量监控需求；限制为需 Windows/PowerShell、依赖本机已有 Codex/Claude Code 使用记录，数值为本地近似值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地 SQLite 与 JSONL 历史获取用量，不直接调用厂商 API
- 支持安装 Claude Code statusLine 以获取 5 小时/7 天状态
- ESP32 经 Wi-Fi 轮询 HTTP 桥端点并用 LVGL 渲染
- 刷新间隔、桥地址与手动 token 上限均可配置

## 适用场景

- 在桌面小屏上随时查看我的 Claude Code 用量与限额状态
- 本地监控 Codex 的 token 消耗而不依赖官方用量 API
- DIY 一个硬件用量仪表盘

## 场景标签

 · 领域:开发工具/硬件监控

## 证据(README 行号)

> L14: Local token and limit dashboard for an ESP32 2.8-inch TFT touch display. The firmware shows local Codex usage and C
> L24: - ESP32 firmware for the ESP32-2432S028R / CYD-style 240x320 TFT board.

## 星数曲线

```mermaid
xychart-beta
    title "alestanalves/TokenMeter 星数(近 3 点)"
    x-axis ["2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-18 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `30f40423d0c1` · [字段定义](../../DATASET.md)*
