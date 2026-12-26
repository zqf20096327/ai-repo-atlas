# everythings-gonna-be-alright/Hostwatch

⭐ 30 · Swift · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/everythings-gonna-be-alright/Hostwatch) · [官网](https://hostwatch.tech) · 个人维护

**macOS 行为式入侵检测工具，学习基线并提示异常**

面向 macOS 的主机入侵检测应用：root 级 collector 通过 Endpoint Security、DNS 与网络统计监视进程、文件和连接，app 端学习设备行为基线，之后只提示异常；将零散信号关联为故事并绘制网络地图。防护模块含 package guard、启动与文件保护、防火墙，各提供 Watch/Ask/Strict 三档。内置 AI 解释（Claude 或 Apple 端上模型），数据本地加密存储。以 Releases zip 安装包分发，需 Full Disk Access，状态为 prototype。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 行为学习：先学习一天基线，之后仅提示异常
- root collector 与 app 经 Unix socket 通信，仅接受自身代码
- 防护模块 Watch/Ask/Strict 三档模式
- 数据本地加密，密码与令牌记录前脱敏

## 适用场景

- 监视 Mac 上运行进程、文件访问与网络连接的可疑行为
- 发现被投毒的编辑器扩展或 npm 包等供应链攻击迹象
- 为应用启用包守护、启动保护与防火墙

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16:  Hostwatch: intrusion detection that understands your Mac. Learns what
> L34: - 🛡️ **Stop** – package guard, launch and file protection, firewall, Claude Code guard. Each has *Watch*, *Ask* and
> L35: - ✨ **Ask AI** – Claude or Apple's on-device model explains anything. You decide.

## 星数曲线

```mermaid
xychart-beta
    title "everythings-gonna-be-alright/Hostwatch 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-26"]
    y-axis "stars" 1 --> 33
    line [3, 13, 24, 27, 29, 31, 30, 30]
```

2026-11-27 3 → 2026-12-26 30（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `db58f655a8d2` · [字段定义](../../DATASET.md)*
