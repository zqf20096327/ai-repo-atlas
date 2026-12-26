# Honahec/homelab-console

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Honahec/homelab-console) · 个人维护 · 中文 README

**自托管者的 Docker Compose 无 Agent GitOps 管理控制台**

运行在 Cloudflare Workers 上的 GitOps 控制台，用于跨 VPS 与家庭服务器管理 Docker Compose 服务：服务器以类型化 CUE 定义在私有 GitHub 仓库中，变更经 PR 审查后由 GitHub Actions 通过 SSH 部署，服务器无需直连镜像仓库，也无需常驻管理代理。配置编辑带浏览器内 CUE LSP 与 schema 校验，环境变量在客户端用 age 加密。随附 Go CLI、可安装的 Agent Skill 与 stdio MCP 服务器，供 AI 编码代理调用。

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

- GitHub Actions 经 SSH 交付镜像，服务器无镜像仓库访问也能部署（pull_policy: never）
- 类型化 CUE 配置 + 浏览器内 WebAssembly CUE LSP 与严格 schema 校验
- 客户端 age 加密的环境变量，明文凭据不入 Git 与 worker 存储
- 内置 Go CLI、Agent Skill 与 stdio MCP 服务器（dry-run diff、结构化 JSON 输出）

## 适用场景

- 统一管理多台 VPS 和家庭服务器上的 Docker Compose 服务
- 服务器无法直连 Docker Hub 时通过 SSH 转移镜像完成部署
- 用 Git PR 审查流程管理服务器配置变更与部署历史
- 通过 MCP 让 AI 编码代理代为管理主机、部署与加密环境变量

## 场景标签

 · 领域:开发运维/自托管基础设施

## 证据(README 行号)

> L9: Agentless GitOps console for managing Docker Compose services across your VPS and home servers.
> L25: - **Built for both humans and AI coding agents**: Ships a Go CLI (`homelab`), an installable Agent Skill, and a bui

## 星数曲线

```mermaid
xychart-beta
    title "Honahec/homelab-console 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-16 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6f85b108440f` · [字段定义](../../DATASET.md)*
