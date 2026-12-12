# log-z/copaw-docker

⭐ 60 · Python · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/log-z/copaw-docker) · 个人维护 · 中文 README

**为个人 AI 助手 QwenPaw 提供的一键 Docker 部署方案**

面向自托管 QwenPaw（原 CoPaw）个人 AI 助手用户的容器化部署方案：提供 ghcr.io 预构建镜像与 docker compose 编排配置，含 docker run 快速启动、自行构建、数据卷持久化、安全认证开关、端口/网络配置与故障排除文档。镜像以 python:3.13-slim 为基础、非 root 用户运行，并内置针对容器内 Landlock 沙箱探测误判的补丁脚本。官方镜像的存储卷与本项目不通用，需注意迁移。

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

- 提供 docker run 一键启动与 Docker Compose 编排两种运行方式
- 镜像内置 Landlock 沙箱探测补丁脚本（针对 QwenPaw 2.3.0 版本校验）
- 支持安全认证开关、IP 白名单与密码重置管理
- 数据卷覆盖备份、记忆、插件、频道状态等持久化内容

## 适用场景

- 在自己的服务器上容器化运行 QwenPaw 个人 AI 助手
- 快速体验并接入钉钉、飞书、Telegram 等聊天平台
- 需要自定义镜像版本或额外扩展时自行构建

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # QwenPaw Docker 部署方案
> L6: **支持一键构建和运行，相比官方镜像更小**
> L8: QwenPaw（原 CoPaw 项目）是一款个人 AI 助手，部署在你自己的环境中，支持多种聊天平台接入，具备强大的扩展能力。

## 星数曲线

```mermaid
xychart-beta
    title "log-z/copaw-docker 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-11-13 60 → 2026-12-12 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `90bfc096fee3` · [字段定义](../../DATASET.md)*
