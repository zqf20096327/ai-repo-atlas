# Jamailar/AgenMobi

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Jamailar/AgenMobi) · [官网](https://agenmobi.com/) · 个人维护 · 中文 README

**macOS 上的多设备真机控制台与 AI 工作流桌面应用**

面向 Android 与 iPhone 真机的 macOS 桌面控制台：提供设备墙预览、单设备鼠标键盘控制、群组同步批量操作、账号/SIM/短信管理；内置按设备 AI 聊天、可视化流程工作流编辑器与定时任务，并通过本地 MCP Server、HTTP API 与 A2A 1.0 Agent Card 让 Claude、Cursor 等外部 agent 操作真机。设有 Human-AI 安全门，人工输入暂停 AI、一键接管。基于 Electron，从源码运行或自行打包为 .app/.dmg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android（无线/USB）与 iPhone（AirPlay 镜像 + 蓝牙 HID，或 iOS 27+ 原生 USB）多平台连接
- 内置 MCP Server / Local HTTP API / A2A 1.0 三种本地开放协议
- 群组 leader-follower 同步输入与批量安装/截图/推图
- Human-AI 安全门：人工暂停 AI、一键接管并取消待写入操作

## 适用场景

- 在 Mac 上集中控制与群控多台真机做批量维护
- 搭建可视化 AI 工作流自动操作手机
- 让 Claude/Cursor 等外部 agent 通过 MCP 接管真机操作
- 管理多设备账号、SIM 库存与短信收发

## 场景标签

`工作流自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: AgenMobi unifies **live device-wall previews, single-device touch & keyboard control, synchronized group control, ba
> L19: |**Built-in AI & Workflows**|Per-device AI chat, Mac-side file & web material preprocessing (PDF/Word/HTML long-scr
> L20: |**Open Protocol Integrations**|Built-in local stdio **MCP Server**, REST-style **Local HTTP API**, and standard **

## 星数曲线

```mermaid
xychart-beta
    title "Jamailar/AgenMobi 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `92cd61393e18` · [字段定义](../../DATASET.md)*
