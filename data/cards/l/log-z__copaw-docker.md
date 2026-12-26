# log-z/copaw-docker

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/log-z/copaw-docker) · 个人维护 · 中文 README

**个人 AI 助手 QwenPaw 的 Docker 一键部署方案**

为 QwenPaw（原 CoPaw）个人 AI 助手提供的第三方 Docker 部署方案：提供预构建镜像（ghcr.io/Docker Hub）与 docker compose/docke run 一键启动，覆盖安全认证配置、数据卷持久化、多频道接入环境、端口与网络配置说明。镜像基于 python:3.13-slim，以非 root 用户运行，并内置对上游 Landlock 沙箱探测误判的修正脚本；文档还列出数据目录结构随版本的迁移说明与常见故障处理。仅适用于自托管 QwenPaw 的场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预构建镜像与 Docker Compose 一键部署
- 内置 Landlock 沙箱探测修正补丁脚本（带版本与 SHA-256 校验）
- copaw-data 数据卷持久化配置、会话、记忆与插件
- 支持 18 个聊天频道接入的运行环境（钉钉/飞书/Telegram/Discord 等）

## 适用场景

- 在自己的服务器上用 Docker 快速跑起 QwenPaw 个人助手
- 需要自定义镜像或预装扩展（如本地模型插件）时自建镜像
- 已有部署升级到新版时处理数据卷与工作目录迁移

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # QwenPaw Docker 部署方案
> L8: QwenPaw（原 CoPaw 项目）是一款个人 AI 助手，部署在你自己的环境中，支持多种聊天平台接入，具备强大的扩展能力。
> L17: > ⚠️ **QwenPaw 支持可选的安全认证功能。对于未启用的部署，切勿将服务端口暴露到公网！** ⚠️

## 星数曲线

```mermaid
xychart-beta
    title "log-z/copaw-docker 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-11-27 60 → 2026-12-26 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4d877ae1d1a5` · [字段定义](../../DATASET.md)*
