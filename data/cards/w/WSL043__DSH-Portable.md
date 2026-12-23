# WSL043/DSH-Portable

⭐ 128 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/WSL043/DSH-Portable) · [官网](https://wsl043.github.io/DSH-Portable/) · 个人维护 · 中文 README

**把 DeepSeek Harness 桌面端做成单文件夹便携版，随 USB 迁移**

为 DeepSeek Harness 提供的便携化发行版：0.x 稳定版覆盖 Windows x64、macOS（arm64/x64）与 Linux（AppImage/完整文件夹），1.x 候选版在 Windows x64 上将官方桌面端封装进便携文件夹。会话、设置、插件与工作区集中存储于同一文件夹，可整体复制到 USB 或同系统架构的电脑继续使用；内置设置内更新、离线更新、修复与回滚工具、核心版本选择（最多保留 5 个已验证版本）以及插件索引管理。项目为独立社区维护，声明与 DeepSeek 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件夹便携：数据（会话/设置/插件/工作区）随文件夹整体迁移
- 三平台构建，Windows 提供在线启动器/标准 ZIP/含 WebView2 离线 ZIP 三种包
- 1.x 每小时同步官方桌面端更新通道，发布前做签名、SHA-512、更新与恢复校验
- 内置恢复工具（DSH-Recovery.exe）与最多 5 个可切换核心版本

## 适用场景

- 在无安装权限的电脑上运行 DeepSeek Harness 桌面端
- 把工作环境装进 USB，在多台电脑间迁移会话与插件
- 离线环境下通过文件方式更新客户端并保留数据

## 场景标签

 · 领域:桌面工具/AI 客户端

## 证据(README 行号)

> L7:  Portable DeepSeek Harness: copy one folder to a USB drive and keep working on another computer.
> L8:  Stable 0.x runs on Windows, macOS, and Linux. The 1.x release candidate runs the official Desktop on Windows x64.
> L34: DSH-Portable is an independent community distribution. Hands-on maintenance and Portable releases may become less f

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `639ffd58df3b` · [字段定义](../../DATASET.md)*
