# openclaw/ask-molty

⭐ 30 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/openclaw/ask-molty) · [官网](https://docs.openclaw.ai) · 组织维护

**OpenClaw 文档站问答 agent：检索文档与源码后回答**

Ask Molty 是 OpenClaw 的文档 agent，运行 docs-chat.openclaw.ai 背后的 Cloudflare Worker。导出脚本将文档镜像、源码与 GitHub issues/PRs 构建为只读 JSONL 工作区；Worker 做确定性候选检索，把匹配文件挂载到内存工作区，供模型调用 search/read/list/run_shell 等工具，工具循环完成后直接返回答案，带四轮工具上限与只读假 shell（限 rg/grep/cat 等命令）。通过 OpenClaw ID OIDC 登录，依赖 OPENAI_API_KEY。仅提供本地构建与部署命令，无独立安装说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cloudflare Worker 架构：检索 JSONL 索引后仅挂载最佳匹配文件
- 四轮工具循环：search_workspace / read_workspace / list_workspace / run_shell
- run_shell 为只读假实现，仅支持 rg/grep/cat/head/ls/find，无网络与写操作
- 通过 OpenClaw ID（OIDC）登录，会话按 host 作用域

## 适用场景

- 在 docs.openclaw.ai 向文档 agent 提问并获得带 GitHub 引用的回答
- 为 OpenClaw 仓库重建或定制检索工作区
- 部署面向文档站的检索增强问答服务

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Ask Molty is the OpenClaw documentation agent.
> L10: - the system prompt and tool loop
> L12: - retrieval artifacts consumed by the Worker

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/ask-molty 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-19"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-20 29 → 2026-12-19 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a90c1f0bb723` · [字段定义](../../DATASET.md)*
