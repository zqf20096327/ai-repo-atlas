# log-z/copaw-docker

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/log-z/copaw-docker) · 个人维护 · 中文 README

**个人 AI 助手 QwenPaw 的 Docker 一键部署方案**

为 QwenPaw（原 CoPaw）个人 AI 助手提供 Docker 化部署：支持 docker run 快速启动、Docker Compose 管理与本地构建三种方式，镜像基于 python:3.13-slim、以非 root 用户运行。提供认证开关与白名单、数据卷持久化、子路径部署、Landlock 沙箱探测补丁，并预装频道 SDK 与 ffmpeg。声称相比官方镜像更小，且存储卷与官方镜像不通用，迁移需注意版本差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- docker run / Docker Compose / 本地构建三种部署方式
- 安全认证开关、IP 白名单与默认 127.0.0.1 端口绑定
- 镜像内置 Landlock 沙箱探测补丁与版本哈希校验
- 数据卷持久化：备份、记忆、插件、会话转录等目录

## 适用场景

- 在自己的服务器上以容器方式运行 QwenPaw 个人 AI 助手
- 接入钉钉/飞书/Telegram 等聊天频道作为助手入口
- 需要自定义镜像扩展（codex/local/whisper 等 extras）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # QwenPaw Docker 部署方案
> L8: QwenPaw（原 CoPaw 项目）是一款个人 AI 助手，部署在你自己的环境中，支持多种聊天平台接入，具备强大的扩展能力。
> L6: **支持一键构建和运行，相比官方镜像更小**

## 星数曲线

```mermaid
xychart-beta
    title "log-z/copaw-docker 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-12-02 60 → 2027-01-01 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `50b1c07b10cc` · [字段定义](../../DATASET.md)*
