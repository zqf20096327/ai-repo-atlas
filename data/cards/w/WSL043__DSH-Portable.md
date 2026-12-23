# WSL043/DSH-Portable

⭐ 128 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/WSL043/DSH-Portable) · [官网](https://wsl043.github.io/DSH-Portable/) · 个人维护 · 中文 README

**DeepSeek Harness 的便携版发行：会话与配置随文件夹迁移**

DeepSeek Harness 的独立社区便携版发行：把应用、会话、设置、插件和工作区集中在一个文件夹内，可复制到 U 盘并在同操作系统同架构的电脑上继续使用。0.x 稳定版提供 Windows x64、macOS（arm64/x64）与 Linux（AppImage/完整文件夹）下载，支持应用与核心版本分离更新、离线更新、修复与回滚；1.x RC 将官方 Windows 桌面端封装进便携文件夹并按小时校验官方更新源。插件通过社区索引安装。项目使用 Apache-2.0 许可，与 DeepSeek 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件夹便携：会话、设置、插件与工作区随文件夹在 U 盘/多机间迁移
- 0.x 支持 Windows/macOS/Linux 三平台，应用与 DSH 核心可分别更新
- 1.x RC 封装官方 Windows 桌面端，按小时校验官方更新源并支持签名/SHA-512 校验
- 离线更新、目标修复与回滚工具（DSH-Recovery.exe，Shift 启动进入）

## 适用场景

- 在多台电脑间携带同一套 DeepSeek Harness 会话与工作区
- 目标机器无网络或缺 WebView2 时做离线部署
- 管理多个已验证的 DSH 核心版本并可回滚

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Portable DeepSeek Harness: copy one folder to a USB drive and keep working on another computer.
> L34: DSH-Portable is an independent community distribution. Hands-on maintenance and Portable releases may become less f
> L79: The 1.x workflow checks the official Windows Desktop feeds on an hourly schedule. It publishes each channel after s

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/DSH-Portable 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 100 --> 130
    line [102, 103, 104, 105, 106, 108, 113, 114, 116, 117, 119, 121, 123, 124, 128, 128]
```

2026-11-24 102 → 2026-12-23 128（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2714df00e1cd` · [字段定义](../../DATASET.md)*
