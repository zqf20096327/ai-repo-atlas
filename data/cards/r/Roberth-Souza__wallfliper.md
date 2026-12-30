# Roberth-Souza/wallfliper

⭐ 16 · Python · GPL-3.0 · 推送 2026-11-18 · [GitHub](https://github.com/Roberth-Souza/wallfliper) · 个人维护

**Wayland 下的 Rofi 风格壁纸选择器，键盘优先**

面向支持 wlr-layer-shell 的 Wayland 合成器（Hyprland/Sway/river/Wayfire/niri）的极简壁纸选择器：以键盘为主的卡片式浏览，支持静态图（swww）与循环视频壁纸（mpvpaper），提供多种切换动画、按类型或主色过滤、试听模式、登录后恢复上次壁纸，并可通知 matugen/pywal 等工具按壁纸重新生成系统配色。作者声明代码大部分借助 Claude Code 等 AI 工具以低代码方式编写；轮廓过渡动画为可选功能，依赖 onnxruntime。不含 Docker 或 pip 安装路径，需从发行版装 PySide6。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持静态图与循环视频壁纸（swww / mpvpaper）
- 多种切换动画：扫掠、涟漪、六边形网格、可选 onnxruntime 轮廓过渡
- 按类型或主色过滤、试听模式、登录后恢复上次壁纸
- 与 matugen / wallust / pywal / noctalia 联动重新生成系统配色

## 适用场景

- 在 Hyprland/Sway/niri 上用键盘快速挑选并切换壁纸
- 给桌面设置视频壁纸并在重启后自动恢复
- 换壁纸后让系统配色跟随壁纸重新生成

## 场景标签

 · 领域:Linux 桌面工具/壁纸管理

## 证据(README 行号)

> L32: Wallfliper draws its picker as a `wlr-layer-shell` overlay and delegates painting to `swww`/`mpvpaper`, so it targe
> L64: |`onnxruntime` + `numpy` (Python)|the **silhouette** transition — Arch: `python-onnxruntime-cpu` (pulls in `python-

## 星数曲线

```mermaid
xychart-beta
    title "Roberth-Souza/wallfliper 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-27", "2026-12-30"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-01 15 → 2026-12-30 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `531f7ce059b7` · [字段定义](../../DATASET.md)*
