# epicsagas/alcove

⭐ 18 · Rust · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/epicsagas/alcove) · [官网](https://epicsagas.github.io/alcove/) · 组织维护 · 中文 README

**给 AI 编码代理按需检索私有项目文档的本地服务器**

Alcove 是一个 Rust 编写的本地 HTTP API 服务器（兼容 MCP），让 AI 编码代理按需检索项目私有文档，而非将全部文档塞入上下文：提供 BM25+向量混合搜索、tree-sitter 代码结构索引（覆盖 12 种语言）、policy.toml 文档规范校验，以及 validate/lint 检查缺失文件、断链与过时标记。通过插件支持 Claude Code、Codex、Antigravity、Grok Build 接入；文档存于本机 DOCS_ROOT。安装后需运行 alcove setup 初始化；Windows 无预编译二进制，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25+向量混合搜索，代理按相关性拉取所需文档
- tree-sitter 代码索引覆盖 12 种语言的模块/函数/类型结构
- 一次配置多代理共享同一文档访问，CWD 自动识别项目
- policy.toml 规范校验与 lint 检查断链、孤儿文档、过时标记

## 适用场景

- 让编码代理每次会话能查到项目架构与历史决策文档
- 多个 AI 编码代理共享一套标准化文档层
- 将散落的私有文档集中管理且不进入公开仓库
- 用 Obsidian 等工具的笔记一键提升进文档库

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L29: Alcove is an HTTP API server that gives AI coding agents on-demand access to your private project docs — **BM25 + v
> L61: Alcove doesn't inject your docs. **Agents search for what they need, when they need it.**
> L296: |`/index-code`|POST|Index source code via tree-sitter|

## 星数曲线

```mermaid
xychart-beta
    title "epicsagas/alcove 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-24 17 → 2026-12-23 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3a787c90029a` · [字段定义](../../DATASET.md)*
