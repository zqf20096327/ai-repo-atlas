# sineom-1/gpt-pool-studio

⭐ 4 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/sineom-1/gpt-pool-studio) · [官网](https://github.com/sineom-1/gpt-pool-studio) · 个人维护 · 中文 README

**自部署 GPT 号池管理与 OpenAI 兼容 API 网关**

面向多账号 / ChatGPT 普号池的自托管项目，提供 OpenAI 兼容 API 网关与可视化管理控制台。核心机制包括：多格式账号批量导入（Token / TXT / CSV / JSON / CPA / sub2api）、Refresh Token 自动续期与凭据失效重登、独立用户 API Key 管理、文生图 / 改图 / GIF 工作台、7 天定期自动清理。支持本机脚本启动与 Docker Compose 部署，提供 Cherry Studio / New-API / One-API / Open WebUI 一键接入模板；实际可用模型与生成结果取决于账号与上游服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准 OpenAI 兼容接口（/v1/chat/completions、/v1/images/generations 等）与独立用户 API Key
- 号池管理：多格式批量导入、Refresh Token 自动续期、失效账号重新登录恢复
- 支持本机零 Docker 运行与 Docker Compose 多架构镜像（GHCR）部署
- 适配移动端的管理控制台与定期自动清理机制

## 适用场景

- 自部署 ChatGPT 普号池并统一通过 OpenAI 兼容接口供客户端调用
- 批量导入与维护多个账号，自动续期与重新登录失效凭证
- 用内置工作台进行文生图 / 改图任务并留存历史记录
- 通过 Cherry Studio / Open WebUI 等客户端一键接入本地网关

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L13: 面向多账号 / GPT 普号池的开箱即用 **OpenAI 兼容 API 网关与可视化管理控制台**。支持本机零 Docker 运行与 Docker Compose 一键部署，内置多格式普号批量导入、凭证自动恢复、文生图 / 改图
> L24: - **标准 OpenAI 兼容接口**：提供 `/v1/models`、`/v1/chat/completions`、`/v1/responses`、`/v1/images/generations`、`/v1/images/ed

## 星数曲线

```mermaid
xychart-beta
    title "sineom-1/gpt-pool-studio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7c1d8a1b88cd` · [字段定义](../../DATASET.md)*
