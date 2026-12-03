# NathanNeurotic/PS2-Servers

⭐ 43 · Python · AFL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/NathanNeurotic/PS2-Servers) · [官网](https://nathanneurotic.github.io/PS2-Servers/) · 个人维护

**为 PS2 家庭brew提供局域网游戏/文件服务器的桌面工具**

为支持网络加载的 PS2 家庭brew程序运行游戏与文件服务器，提供 UDPFS、SMBv1、SMBv2/3、HTTP、NFS、UDPBD 等协议模式，配套 RetroAchievements 控制台模式与 SQLite 游戏库编目（扫描镜像、读取盘 ID、转换封面 PNG）。发行形态包括 Windows/Linux/macOS 桌面包、Android APK、面向路由器/NAS 的 Go 版 Edge 以及终端 Core 版。默认端口与加载器配置均需用户自行核对，游戏元数据目录不包含游戏文件本体。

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

- 支持 UDPFS/SMBv1/SMBv2/3/HTTP/NFS/UDPBD 多协议服务器模式
- 提供 Desktop（Tkinter GUI）、Core（终端）、Edge（Go，路由器/NAS）与 Android 四种运行形态
- SQLite 游戏库：镜像扫描、盘 ID 读取、封面转 8-bit PNG、JSON 元数据导入导出
- 内置更新检查并校验 SHA-256 后安装

## 适用场景

- 在局域网内为 OPL/RiptOPL 等 PS2 加载器提供游戏文件服务
- 在路由器、NAS 或树莓派上以 Edge 版无头运行服务器
- 用 Android 手机通过 USB 网络共享让 PS2 联网
- 批量整理 PS2 镜像的标题、盘 ID 与封面图

## 场景标签

 · 领域:游戏/网络服务工具

## 证据(README 行号)

> L13: PS2 Servers runs game and file servers for network-capable PlayStation 2
> L14: homebrew. **Desktop** provides a Tkinter launcher; **Core** runs the same Python
> L15: servers from a terminal; **Edge** is a separate Go server for routers, NAS,

## 星数曲线

```mermaid
xychart-beta
    title "NathanNeurotic/PS2-Servers 星数(近 12 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03"]
    y-axis "stars" 27 --> 44
    line [29, 30, 28, 34, 36, 37, 38, 39, 41, 42, 43, 43]
```

2026-10-31 29 → 2026-12-03 43（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `bddb1965542a` · [字段定义](../../DATASET.md)*
