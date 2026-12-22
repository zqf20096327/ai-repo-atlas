# microsoft/vscode-linux-build-agent

⭐ 48 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/vscode-linux-build-agent) · 组织维护

**VS Code 项目使用的 Linux CI 构建代理配置仓库**

微软 VS Code 项目用于 Linux 构建流程的代理仓库：README 说明开发方式为推送 main 分支，并提供容器镜像构建说明，使用官方 Alpine 3.22.8 基础镜像（经 vscodehub.azurecr.io 缓存规则），需先部署 acr-cache.bicep 模板并配置 Docker Hub 凭据，创建 linux-build-docker-alpine 认证缓存规则；还给出在退役旧缓存规则前需重建并验证两种 Alpine 架构的操作注意事项。README 未描述面向终端用户的功能，属内部构建基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Alpine 构建与一致性测试容器镜像
- 通过 acr-cache.bicep 模板创建 ACR 认证缓存规则
- 构建流程通过推送 main 分支触发

## 适用场景

- 为 VS Code 项目的 Linux 构建提供容器镜像
- 维护 ACR 缓存规则以加速镜像拉取

## 场景标签

 · 领域:开发工具/持续集成

## 证据(README 行号)

> L1: # VS Code Linux Build Agent
> L11: Alpine build and sanity-test images use the official Alpine 3.22.8 image via `vscodehub.azurecr.io/cache/docker/lib

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/vscode-linux-build-agent 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-13", "2026-12-22"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-23 46 → 2026-12-22 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 low · 依据 README sha `f8a308626930` · [字段定义](../../DATASET.md)*
