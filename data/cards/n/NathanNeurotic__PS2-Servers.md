# NathanNeurotic/PS2-Servers

⭐ 46 · Python · AFL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/NathanNeurotic/PS2-Servers) · [官网](https://nathanneurotic.github.io/PS2-Servers/) · 个人维护

**为 PS2 网络自制软件运行游戏与文件服务器**

为支持网络的 PlayStation 2 自制软件（OPL、RiptOPL、NHDDL/Neutrino 等）运行游戏与文件服务器，提供 UDPFS、SMBv1/v2/v3、HTTP、NFS 4.0、UDPBD 等协议模式。发行形态包括 Tkinter 图形界面的 Desktop、终端运行的 Core、面向路由器/NAS/树莓派的无头 Edge（Go 编写）以及 Android 原生应用。Desktop 附带 SQLite 游戏库、ISO/CSO/ZSO/CHD 索引与封面转换功能；README 中未描述任何 AI 功能，主题标签中的 ai/llm 与正文内容不符。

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

- 支持 UDPFS、SMBv1/v2/v3、HTTP、NFSv4、UDPBD 七种服务器模式
- Desktop/Core/Edge/Android 四种发行形态，覆盖 Windows/Linux/macOS/Android 及无头设备
- 提供 Docker 镜像（Core 与 Edge，amd64/arm64）
- Desktop 含 SQLite 游戏库、光盘 ID 检查与 8-bit PNG 封面转换

## 适用场景

- 在局域网内为 PS2 的 OPL/RiptOPL 提供游戏文件服务
- 在路由器、NAS 或树莓派等无头设备上运行 PS2 服务器
- 在 Android 手机上通过热点/USB 网络共享为 PS2 供游戏或联网

## 场景标签

 · 领域:游戏/网络工具

## 证据(README 行号)

> L16: PS2 Servers runs game and file servers for network-capable PlayStation 2
> L17: homebrew. **Desktop** provides a Tkinter launcher; **Core** runs the same Python
> L18: servers from a terminal; **Edge** is a separate Go server for routers, NAS,

## 星数曲线

```mermaid
xychart-beta
    title "NathanNeurotic/PS2-Servers 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-07"]
    y-axis "stars" 27 --> 47
    line [28, 34, 36, 37, 38, 39, 41, 42, 43, 46, 46]
```

2026-11-07 28 → 2026-12-07 46（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `456408dd6733` · [字段定义](../../DATASET.md)*
