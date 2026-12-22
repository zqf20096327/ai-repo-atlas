# newdee/prompt-shelf

⭐ 181 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/newdee/prompt-shelf) · 个人维护

**为开发者与 AI 工程师提供带版本控制的提示词管理系统**

Prompt Shelf 是一个提示词管理系统，提供类 Git 的版本控制：提交历史、版本对比、回滚。它将提示词与应用代码分离，通过 REST API 集成到开发流程，支持 JWT 认证与角色权限控制，使用 MySQL 与 Dragonfly/Redis 缓存。部署方式为 Docker Compose 一键启动。限制方面：需要 Docker 环境与 MySQL/Redis 服务，README 未提供二进制安装包；许可证为 MITNC-1.0（非商业），README 未说明商用授权条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类 Git 的提示词版本控制：commit 历史、版本对比、回滚与 revert
- REST API 接口用于集成到开发工作流
- JWT 认证与基于角色的权限控制，含管理员用户管理接口
- Dragonfly/Redis 缓存提示词读取

## 适用场景

- 把提示词从应用代码中剥离出来统一管理
- 团队协作迭代提示词并追踪修改历史
- 不改动代码即可切换提示词版本做 A/B 测试

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A prompt management system with version control capabilities, built with Rust and modern web technologies.
> L13: PromptShelf addresses these challenges by providing Git-like version control specifically designed for AI prompts.
> L19: - **REST API Interface**: Integrate prompt management directly into development workflows

## 星数曲线

```mermaid
xychart-beta
    title "newdee/prompt-shelf 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 180 --> 182
    line [181, 181]
```

2026-12-21 181 → 2026-12-22 181（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3ae1109685cb` · [字段定义](../../DATASET.md)*
