# a775828b-dot/OmniKVM-One

⭐ 3 · Python · 推送 2026-12-07 · [GitHub](https://github.com/a775828b-dot/OmniKVM-One) · 个人维护 · 中文 README

**开源掌上硬件 KVM：看屏控机开关机，可接入 AI Agent**

64×48 mm 四层贴片 PCB 的 USB 3.0 HDMI KVM 套件，硬件由 GL3510 Hub、MS2130 采集芯片与 CH32V203 主控组成，提供 HDMI 采集、键鼠注入与 ATX 电源控制。配 Windows 原生 Win32/D3D11 客户端与 Android 平板 App，支持双向剪贴板与文件同步。内置本地 MCP/HTTP 控制桥接，可将屏幕画面与键鼠控制接入 AI Agent，在 BIOS、登录界面等无系统环境操作。制造方式为上传 Gerber/BOM 至嘉立创打样贴片，固件经 Type-C 一线刷写。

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

- MS2130 无压缩 1080p60 HDMI 采集与 CH32V203 键鼠/电源控制
- 纯原生 Win32 C++ 客户端（D3D11 渲染、无外部依赖）与 Android 平板 App
- 本地 MCP Server JSON / HTTP 桥接，接入 Cursor/Claude 等 AI Agent 看屏控机
- 单线 Type-C 同时刷写两颗芯片固件，无需外部烧录器

## 适用场景

- 在 BIOS、登录界面或目标机系统不可用时远程查看屏幕并控制键鼠
- 让 AI Agent 直接操作目标电脑完成部署与排障
- 用平板作为便携控机终端，含音频直通与文件互传

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  开源软硬一体 1K60 / 2K50 USB 3.0 物理 KVM + AI Agent 硬件级控机套件（64 × 48 mm 四层纯贴片）
> L31: - **AI Agent 原生友好（点击工具栏蓝色 `AI接入` 按钮即可使用）**：
> L32:  - **开箱即用**：内置 `127.0.0.1:8765` 本地控制桥接，点击工具栏 **`AI接入`** 一键复制通用提示词或本机自适应 **MCP Server JSON**，粘贴给任意 AI Agent（Cursor /

## 星数曲线

```mermaid
xychart-beta
    title "a775828b-dot/OmniKVM-One 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d8672a56dc0c` · [字段定义](../../DATASET.md)*
