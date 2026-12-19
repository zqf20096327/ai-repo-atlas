# grichard99/omalumo

⭐ 7 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/grichard99/omalumo) · [官网](https://lumo.proton.me) · 个人维护

**Omarchy 插件：一键安装并以快捷键调出 Proton Lumo 桌面 AI**

OmaLumo 是一个 Omarchy 原生插件，将 Proton 官方 Lumo 桌面应用集成进 Omarchy 顶栏：通过 Super + Shift + L 以 Hyprland special workspace 弹窗形式滑入/滑出 Lumo 聊天界面。插件本身不托管或修改 Lumo，而是下载 Proton 官方 .deb，用 minisign 验签、sha512 固定指纹后经 makepkg/pacman 安装，GitHub Action 每 12 小时检查新版本并验签后发起更新 PR。不编辑用户 Hyprland 配置，提供弹窗/全屏/平铺切换与更新通知开关，卸载走 pacman。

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

- 一键 omarchy plugin add 安装，点击即装 Proton 官方 Lumo 应用
- Hyprland special workspace 弹窗，Super+Shift+L 滑入滑出，后台保持运行
- minisign 验签 + sha512 指纹固定的官方包分发与一键更新
- 不改动用户 Hyprland 配置文件，禁用即恢复

## 适用场景

- 在 Omarchy 桌面随时用快捷键调出 Lumo 私密 AI 对话
- 以验签方式安装并自动跟进 Proton Lumo 官方更新
- 不想手写 Hyprland 快捷键与窗口规则的 Omarchy 用户

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: OmaLumo is a native Omarchy plugin. One command adds it, a cat appears in your bar, and one click installs Proton's
> L90: OmaLumo doesn't host, rebuild or modify Lumo. It installs **Proton's official Lumo desktop app**, the exact file Pr

## 星数曲线

```mermaid
xychart-beta
    title "grichard99/omalumo 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-10 3 → 2026-12-19 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `26cb91b50a8f` · [字段定义](../../DATASET.md)*
