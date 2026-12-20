# NathanNeurotic/PS2-Servers

⭐ 51 · Python · AFL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/NathanNeurotic/PS2-Servers) · [官网](https://nathanneurotic.github.io/PS2-Servers/) · 个人维护

**为 PS2 网络自制软件提供游戏与文件服务器的多平台工具**

为具备网络功能的 PlayStation 2 自制软件运行游戏与文件服务器：桌面版提供 Tkinter 启动器和七种服务卡片，Core 版以命令行运行同样的 Python 服务器，Edge 版是面向路由器/NAS/树莓派的无头 Go 服务器，Android 版在 5.0+ 设备本地运行。支持 UDPFS、SMBv1/v2/v3、HTTP、NFSv4、UDPBD 协议，并含 RetroAchievements 集成、SQLite 游戏库索引、封面转换与 RiptOPL 配置生成。选择协议需以加载器实际支持为准，服务器模式不会为 PS2 应用添加协议。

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

- 七种协议模式：UDPFS、SMBv1/v2/v3、HTTP、NFSv4、UDPBD
- 桌面/Core/Edge/Android 四种发行形态，覆盖 Windows/Linux/macOS/Android/无头设备
- SQLite 游戏库目录：ISO/CSO/ZSO/CHD 导入、disc ID 检查、8-bit PNG 封面转换
- RetroAchievements 集成与 RiptOPL 配置行生成

## 适用场景

- 在局域网内通过 SMB/UDPFS 等协议为 OPL 加载 PS2 游戏
- 在路由器、NAS 或树莓派等无头设备上跑游戏服务器
- 在 Android 手机热点/USB 网络共享下直连 PS2 联机
- 批量索引和整理本地 PS2 镜像库与封面

## 场景标签

 · 领域:游戏/网络服务工具

## 证据(README 行号)

> L16: PS2 Servers runs game and file servers for network-capable PlayStation 2
> L17: homebrew. **Desktop** provides a Tkinter launcher; **Core** runs the same Python

## 星数曲线

```mermaid
xychart-beta
    title "NathanNeurotic/PS2-Servers 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 38 --> 52
    line [39, 41, 42, 43, 46, 49, 50, 51, 51]
```

2026-11-21 39 → 2026-12-20 51（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `c8b4ce518ccb` · [字段定义](../../DATASET.md)*
