# Public-Bytes/1Helm

⭐ 9 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Public-Bytes/1Helm) · [官网](https://1helm.com) · 组织维护

**部署到自有 Cloudflare 账户、自带 AI 密钥的个人 AI 工作区**

1Helm 是可部署到用户自己 Cloudflare 账户的个人 AI 工作区，仓库包含 Worker、Web 应用、channel computer 容器镜像及可选手机/桌面客户端。核心机制：Channels 将对话、持久记忆与 Notebook 集中管理；channel computer 提供云上代码执行与持久化文件工作区；AI 通过用户自有的 OpenAI 兼容端点、模型与密钥接入。限制：需 Cloudflare Workers Paid 账户、域名 Email Service；公共安装为单所有者服务器；核心为 AGPL-3.0，ee 目录单独许可且在公共安装中禁用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Channels 整合对话、记忆与 Notebook，跨任务保留上下文
- channel computer 提供托管于 Cloudflare 的代码执行与持久化工作区
- 自带密钥接入任意 OpenAI 兼容提供商
- 支持 Web/PWA 及可选手机和桌面客户端

## 适用场景

- 部署一个由自己账户付费、密钥自管的个人 AI 助手
- 让 agent 在云端计算机上运行代码和处理文件
- 跨设备访问同一工作区并保留长期记忆

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: 1Helm is a personal AI workspace on Cloudflare. This repository contains the Worker, web app, channel computer imag
> L20: - **Keep context across tasks.** Channels bring together conversations, memory, and a Notebook for the things you w
> L22: - **Bring your own AI.** Connect an OpenAI-compatible provider using your own endpoint, model, and key.

## 星数曲线

```mermaid
xychart-beta
    title "Public-Bytes/1Helm 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-16"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-11-23 9 → 2026-12-16 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f66df66afba7` · [字段定义](../../DATASET.md)*
