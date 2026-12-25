# vunokfertoas/desktop-app

⭐ 66 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/vunokfertoas/desktop-app) · [官网](https://vunokfertoas.github.io/desktop-app/) · 个人维护

**将网站封装为桌面应用配置的 CLI 工具箱**

一个 CLI 工具，将任意网站封装为轻量桌面应用的配置文件，覆盖窗口尺寸、托盘、快捷键预设，并导出构建命令。以 Python 实现，从源码安装后运行 scan 命令生成 Pake 风格配置与评分输出。自身不构建二进制文件，仅生成配置与构建命令，FAQ 中说明需搭配 Tauri/Electron 壳（如 Pake）完成实际打包。面向希望把网站做成桌面应用的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网站 → Pake 风格配置生成
- 窗口/托盘/快捷键预设
- 导出构建命令，自身不构建二进制
- 提供在线窗口配置器页面

## 适用场景

- 把常用网站封装成带托盘和快捷键的桌面应用
- 生成 Pake 等打包工具所需的配置与构建命令
- 对比不同桌面化方案（Pake/electron/flutter）的评分快照

## 场景标签

 · 领域:开发者工具/桌面应用

## 证据(README 行号)

> L9:  Desktop app toolkit: wrap any website into a lightweight desktop app config — window size, tray, shortcuts — from a
> L39: **Does this build binaries?** — No — it generates configs and build commands.
> L13: - Site → Pake-style config

## 星数曲线

```mermaid
xychart-beta
    title "vunokfertoas/desktop-app 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 70
    line [18, 66, 66]
```

2026-12-21 18 → 2026-12-25 66（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6afc52565437` · [字段定义](../../DATASET.md)*
