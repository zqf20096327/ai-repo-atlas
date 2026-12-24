# NathanNeurotic/PS2-Servers

⭐ 51 · Python · AFL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/NathanNeurotic/PS2-Servers) · [官网](https://nathanneurotic.github.io/PS2-Servers/) · 个人维护

**为 PS2 网络自制软件运行游戏与文件服务器**

为支持网络的 PlayStation 2 自制软件提供游戏与文件服务的多平台工具集：UDPFS、SMBv1/v2/v3、HTTP、NFS、UDPBD 等服务器模式，各模式绑定固定端口并有对应加载器适用说明。提供四个形态：Tkinter 桌面启动器（含 SQLite 游戏库、封面转换、RetroAchievements）、终端 Core、面向路由器/NAS/树莓派的 Go 版 Edge、Android 5.0+ 原生应用。桌面版打包 Python，支持 GitHub Releases 下载与源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AFL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七种服务器模式（UDPFS/SMBv1/SMBv2-3/HTTP/NFSv4/UDPBD）跨 Windows/Linux/macOS/Android
- 桌面版含可搜索 SQLite 游戏库、ISO/CSO/ZSO/CHD 导入与 8-bit PNG 封面转换
- 提供 Docker/Unraid 镜像与树莓派/无头设备适用的 Go 版 Edge
- 内置更新检查并校验 SHA-256 后安装

## 适用场景

- 在局域网用 PC 或 NAS 给 PS2 加载器提供游戏文件服务
- 在 Android 手机热点/USB 网络共享下运行服务器并联机
- 整理 PS2 镜像库并生成 RiptOPL 配置

## 场景标签

 · 领域:游戏/网络工具

## 证据(README 行号)

> L1: RiptOPL · PS2-Servers · launcHER · Simple-Media-System · POPSLoader · cAIntroller · PlayStation 2 Software Plaza
> L16: PS2 Servers runs game and file servers for network-capable PlayStation 2
> L17: homebrew. **Desktop** provides a Tkinter launcher; **Core** runs the same Python

## 星数曲线

```mermaid
xychart-beta
    title "NathanNeurotic/PS2-Servers 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 40 --> 52
    line [41, 42, 43, 46, 49, 50, 51, 51]
```

2026-11-25 41 → 2026-12-24 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `a1fb0f1a2a84` · [字段定义](../../DATASET.md)*
