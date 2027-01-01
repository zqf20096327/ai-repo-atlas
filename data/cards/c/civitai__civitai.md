# civitai/civitai

⭐ 7,345 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/civitai/civitai) · [官网](https://civitai.com) · 组织维护

**Stable Diffusion 模型分享社区平台的开源代码**

Civitai 是一个模型分享平台的源码仓库：用户可注册账号、上传 Stable Diffusion 相关模型（textual inversion、hypernetwork、aesthetic gradients、VAE 等），浏览他人分享的模型并留言协作。技术栈为 Next.js（前后端）、tRPC（API）、Prisma + Postgres（数据库）、Mantine（UI）、Cloudflare（存储）。本地部署依赖 Docker Compose 运行 Postgres、Redis、MinIO、Meilisearch、ClickHouse 等容器；README 说明编排类服务（生成、训练）、Signals、Buzz 在本地环境不工作，部分服务镜像仅限内部成员。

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

- 支持上传与浏览 Stable Diffusion 模型、textual inversion、hypernetwork、VAE 等
- 技术栈：Next.js + tRPC + Prisma/Postgres + Mantine + Cloudflare
- 提供 Docker Compose、Nix flake、devcontainers 三种本地部署路径
- 容器化依赖：Postgres、Redis、MinIO、Meilisearch、ClickHouse

## 适用场景

- 自托管一个模型分享社区站点
- 为 Stable Diffusion 模型提供上传、浏览与评论功能
- 参与 Civitai 平台的贡献与二次开发

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: Our goal with this project is to create a platform where people can share their stable diffusion models (textual in
> L23: We've built this project using a combination of modern web technologies, including Next.js for the frontend, TRPC f
> L38: - Docker, with Compose v2 (`docker compose`, not the

## 星数曲线

```mermaid
xychart-beta
    title "civitai/civitai 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7332 --> 7348
    line [7334, 7333, 7335, 7336, 7337, 7338, 7339, 7340, 7341, 7340, 7341, 7343, 7345, 7344, 7346, 7347, 7345, 7345]
```

2026-12-03 7,334 → 2027-01-01 7,345（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `53c4b44374f2` · [字段定义](../../DATASET.md)*
