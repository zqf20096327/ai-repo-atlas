# laststance/git-gpt-commit

⭐ 34 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/laststance/git-gpt-commit) · [官网](https://www.npmjs.com/package/@laststance/git-gpt-commit) · 个人维护

**给 Git 用户的 AI 生成 commit message 扩展**

npm 安装的 Git 扩展，读取暂存区改动并调用 OpenAI 模型生成 commit message。提供六个子命令：生成提交信息、选择模型、切换提交信息语言（支持 11 种语言）、开关 conventional commit 前缀（feat:/fix: 等）、管理 API key、查看配置。配置持久化在 ~/.git-gpt-commit-config.json；API key 存于用户配置。要求 Node.js 22.12.0 及以上；v0.9.0 为对原 nooqta/git-commit-gpt 修复后发布的 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于暂存改动生成 commit message（git gpt commit）
- 可选 OpenAI 模型，已弃用模型自动映射到最近可用模型
- 提交信息支持 11 种语言与 conventional commit 前缀开关
- 配置与 API key 存储在本地用户配置文件

## 适用场景

- 提交代码时自动生成 commit message
- 统一团队的 conventional commit 前缀规范
- 以多语言输出提交信息

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  <code>An AI-powered Git extension</code> that generates commit messages using OpenAI's models,
> L13: There are two ways to install the Git extension: using npm or manual installation. Node.js 22.12.0 or later is requ
> L56:  Choose from available models (gpt-6-luna, gpt-6.1-terra, gpt-6.2-sol). The default is gpt-6-luna, the cheapest and

## 星数曲线

```mermaid
xychart-beta
    title "laststance/git-gpt-commit 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-06", "2026-12-08"]
    y-axis "stars" 33 --> 36
    line [35, 34, 34]
```

2026-11-08 35 → 2026-12-08 34（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `637bbe963d0c` · [字段定义](../../DATASET.md)*
