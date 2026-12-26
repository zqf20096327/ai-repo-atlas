# arch3rPro/1Panel-Appstore

⭐ 242 · CSS · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arch3rPro/1Panel-Appstore) · [官网](https://arch3rpro.github.io/appstore) · 个人维护 · 中文 README

**为 1Panel 用户提供第三方应用合集的脚本化安装商店**

非官方的第三方 1Panel 应用商店仓库，收录约 80 个开源应用的 Docker 配置，覆盖 AI 应用、文档管理、安全网络、多媒体与运维监控等类别。用户将一段 Shell 脚本加入 1Panel 计划任务即可自动安装与更新应用。仓库另提供 Skill 配置，可在 Cursor、Windsurf、Claude Code 等 AI 客户端中自动生成 1Panel 应用所需的 data.yml、docker-compose.yml 等文件，并附带基于 1Panel 官方 API 的 1panel-devops 面板管理技能。README 声明不对镜像有效性作保证，部分逆向 API 应用已因供应链投毒下架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 1Panel 计划任务脚本一键安装与更新约 80 个开源应用
- 提供 Skill 配置，在 AI 客户端中自动生成 1Panel 应用配置文件
- 1panel-devops 技能通过官方 API 管理多面板节点与应用升级
- 应用按 AI、文档、安全网络、多媒体、运维监控分类组织

## 适用场景

- 在 1Panel 服务器上一键部署 Dify、LobeHub 等 AI 应用
- 自托管 NAS 环境（内网穿透、书签、笔记、下载工具）
- 用 AI 客户端快速生成新的 1Panel 应用配置
- 集中查看各类自托管应用的版本与文档链接

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: - 本仓库包含多个适用于 1Panel 的应用，旨在为用户提供简单、快速的安装与更新体验。应用均为开源项目，支持通过 1Panel 的计划任务功能自动化安装和更新。通过仓库提供的脚本，可以轻松地将应用集成到 1Panel 系统中。
> L36: 本仓库提供了 Skill 配置，支持在 Cursor、Windsurf、Claude Code 等 AI 客户端中快速生成 1Panel 应用配置。
> L83: 以下是当前在本仓库中提供的应用列表及其版本信息，**点击应用名称可查看应用详细介绍文档**

## 星数曲线

```mermaid
xychart-beta
    title "arch3rPro/1Panel-Appstore 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-14", "2026-12-26"]
    y-axis "stars" 237 --> 243
    line [238, 239, 240, 241, 242, 242]
```

2026-11-27 238 → 2026-12-26 242（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bd2cbc5d6fdf` · [字段定义](../../DATASET.md)*
