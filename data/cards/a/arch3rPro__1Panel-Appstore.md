# arch3rPro/1Panel-Appstore

⭐ 242 · CSS · MIT · 推送 2026-12-30 · [GitHub](https://github.com/arch3rPro/1Panel-Appstore) · [官网](https://arch3rpro.github.io/appstore) · 个人维护 · 中文 README

**为 1Panel 用户提供第三方 Docker 应用的一键安装与更新合集**

非官方的 1Panel 第三方应用商店，收录约 90 个开源应用的 Docker 配置，按 AI 与智能应用、文档管理、安全网络、多媒体、运维监控等分类组织。用户在 1Panel 计划任务中粘贴脚本即可安装与自动更新应用。另提供 Skill 配置，可在 Cursor、Claude Code 等 AI 客户端中根据 GitHub 链接自动生成 data.yml、docker-compose.yml 等应用配置；附带 1panel-devops 技能通过官方 API 管理已部署面板。README 声明不对镜像有效性做保证，部分 Free-API 应用曾因供应链投毒下架后重构上架。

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

- 通过 1Panel 计划任务脚本一键安装并自动更新应用
- Skill 配置支持 AI 客户端自动生成完整应用配置（data.yml/docker-compose.yml/双语文档/图标）
- 1panel-devops 技能经官方 API 查看节点负载、升级应用与排查备份失败
- 收录多个 AI 网关、RAG 平台与免费大模型 API 逆向接口应用

## 适用场景

- 在 1Panel 上快速部署 LobeHub、Dify 等自托管 AI 应用
- 用 AI 客户端为开源项目生成 1Panel 应用商店配置
- 集中管理多台面板节点的应用升级与巡检

## 场景标签

 · 领域:服务器运维/应用商店

## 证据(README 行号)

> L10: - 本仓库包含多个适用于 1Panel 的应用，旨在为用户提供简单、快速的安装与更新体验。应用均为开源项目，支持通过 1Panel 的计划任务功能自动化安装和更新。通过仓库提供的脚本，可以轻松地将应用集成到 1Panel 系统中。
> L34: ### 🤖 使用 AI 快速生成应用配置
> L15: - 非官方，第三方应用商店

## 星数曲线

```mermaid
xychart-beta
    title "arch3rPro/1Panel-Appstore 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-14", "2027-01-01"]
    y-axis "stars" 238 --> 243
    line [239, 240, 241, 242, 242]
```

2026-12-03 239 → 2027-01-01 242（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4083b88cbe95` · [字段定义](../../DATASET.md)*
