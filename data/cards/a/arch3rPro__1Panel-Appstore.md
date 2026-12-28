# arch3rPro/1Panel-Appstore

⭐ 242 · CSS · MIT · 推送 2026-12-27 · [GitHub](https://github.com/arch3rPro/1Panel-Appstore) · [官网](https://arch3rpro.github.io/appstore) · 个人维护 · 中文 README

**为 1Panel 面板提供第三方应用合集与一键安装脚本**

个人维护的非官方 1Panel 应用商店仓库，收录 AI 网关、LLM 逆向 API、文档、安全网络、多媒体、运维监控等类别的开源应用，各应用以 Docker 镜像形式打包并提供版本与文档链接。用户将仓库提供的 Shell 脚本粘贴到 1Panel 计划任务即可自动安装和更新应用。另附 Skill 配置，可在 Cursor、Windsurf、Claude Code 等客户端中根据 GitHub 链接生成 1Panel 应用配置文件。仓库声明不对镜像安全性作保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 1Panel 计划任务脚本自动化安装与更新应用
- 收录 AI 网关、LLM API 代理、MCP 工具等多类应用
- 提供 Skill 配置，用 AI 客户端生成 data.yml/docker-compose 等应用配置
- 附 1Panel-DevOps 技能，通过官方 API 管理已部署面板

## 适用场景

- 在 1Panel 面板中一键部署 LobeHub、Dify 等 AI 应用
- 自托管服务器上批量安装网盘、下载、监控等工具
- 用 AI 客户端为新开源项目生成 1Panel 应用配置

## 场景标签

 · 领域:服务器运维/自托管应用分发

## 证据(README 行号)

> L10: - 本仓库包含多个适用于 1Panel 的应用，旨在为用户提供简单、快速的安装与更新体验。应用均为开源项目，支持通过 1Panel 的计划任务功能自动化安装和更新。通过仓库提供的脚本，可以轻松地将应用集成到 1Panel 系统中。
> L34: ### 🤖 使用 AI 快速生成应用配置
> L36: 本仓库提供了 Skill 配置，支持在 Cursor、Windsurf、Claude Code 等 AI 客户端中快速生成 1Panel 应用配置。

## 星数曲线

```mermaid
xychart-beta
    title "arch3rPro/1Panel-Appstore 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-14", "2026-12-28"]
    y-axis "stars" 237 --> 243
    line [238, 239, 240, 241, 242, 242]
```

2026-11-29 238 → 2026-12-28 242（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `d79558701e18` · [字段定义](../../DATASET.md)*
