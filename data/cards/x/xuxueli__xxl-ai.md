# xuxueli/xxl-ai

⭐ 108 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/xuxueli/xxl-ai) · [官网](http://www.xuxueli.com/xxl-ai/) · 个人维护 · 中文 README

**面向团队与个人的云本结合 AI Agent 开发平台**

提供云版（B/S Web 应用）与本地版（跨平台桌面客户端）两种交付形态。云版以 Agent 编排为中枢，组合模型、系统指令、知识库、MCP 与 SKILL，支持一键发布、SSE 流式对话、RBAC 权限与集群部署，依赖 MySQL/Redis/Milvus（可选），带 Docker Compose 部署栈；本地版数据存于本地 SQLite，支持三档权限、工作区隔离与文件/浏览器/终端/Git 工具面板。面向团队编排发布 Agent 与个人本地工作台两类用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 编排：模型+指令+知识库+MCP+SKILL 自由组合，一键发布生成公开访问地址
- 标准化扩展 MCP + SKILL + RAG，文档分片向量化并自动注入对话上下文
- 统一接入 OpenAI 兼容协议，覆盖 Deepseek、智谱GLM、Ollama 等 70+ 厂商
- 本地版三档权限、危险命令拦截，数据存本地 SQLite，断网可用

## 适用场景

- 团队快速搭建并发布带知识库的 Agent 应用
- 通过 MCP 工具与 SKILL 技能扩展 Agent 能力
- 本地桌面端操作本机项目文件与终端而不暴露数据
- 多业务空间隔离下做权限治理与审计

## 场景标签

`Agent 框架` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  XXL-AI, an AI Agent development platform.
> L25: XXL-AI is a “Cloud-Local Integrated” AI Agent development platform, offering two complementary, same-brand delivery
> L53: - 1、Agent 编排：模型 + 系统指令 + 知识库 + MCP + SKILL 自由组合为 Agent，各类资源均支持多选绑定；

## 星数曲线

```mermaid
xychart-beta
    title "xuxueli/xxl-ai 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 83 --> 110
    line [85, 86, 88, 89, 92, 98, 97, 98, 101, 103, 104, 107, 108, 108]
```

2026-12-04 85 → 2027-01-02 108（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3738ff70870d` · [字段定义](../../DATASET.md)*
