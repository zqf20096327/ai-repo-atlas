# everythings-gonna-be-alright/Hostwatch

⭐ 30 · Swift · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/everythings-gonna-be-alright/Hostwatch) · [官网](https://hostwatch.tech) · 个人维护

**面向 macOS 用户的行为式入侵检测工具，学习本机常态并提示异常**

Hostwatch 是一款 macOS 上的基于行为的入侵检测工具（HIDS），处于原型阶段。它采集本机运行进程、文件访问与网络连接等行为数据，先经过学习期建立基线，之后将异常聚合为带时间回溯的活动记录和网络地图向用户提示；提供包管理器守卫、启动项与文件保护、可选防火墙，以及由 Claude 或 Apple 端侧模型驱动的行为解释功能。所有防护均有 Watch/Ask/Strict 三档模式。安装方式为下载 zip 并授予完全磁盘访问权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 学习期基线建模后只提示异常行为，附时间回溯与网络地图
- 提供包守卫、启动项与文件保护、防火墙等多类防护
- Claude 或 Apple 端侧模型解释行为，用户决定是否采取动作
- 数据本地加密存储，密码与令牌在记录前脱敏

## 适用场景

- 监控 Mac 上进程与网络连接的可疑行为
- 防护 npm 等包管理器供应链投毒
- 配置防火墙并限制程序的开机自启与文件访问

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L35: - 🧠 **Learn** – a learning day, then only the unusual reaches you.
> L38: - ✨ **Ask AI** – Claude or Apple's on-device model explains anything. You decide.

## 星数曲线

```mermaid
xychart-beta
    title "everythings-gonna-be-alright/Hostwatch 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-19"]
    y-axis "stars" 1 --> 33
    line [3, 13, 24, 27, 29, 31, 30, 30]
```

2026-11-20 3 → 2026-12-19 30（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c532915e89a0` · [字段定义](../../DATASET.md)*
