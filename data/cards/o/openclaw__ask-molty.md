# openclaw/ask-molty

⭐ 31 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/openclaw/ask-molty) · [官网](https://docs.openclaw.ai) · 组织维护

**基于文档与源码回答 OpenClaw 问题的文档问答 Worker**

Ask Molty 是部署在 Cloudflare Worker 上的问答服务，基于 docs.openclaw.ai 的文档、OpenClaw 源码与 GitHub issues/PR 快照回答问题。导出脚本构建 JSONL 格式的只读工作区索引，Worker 做确定性候选检索后挂载最匹配的文档/源码/GitHub 文件，模型通过 search/read/list/run_shell 四类工具循环取材并给出流式回答；run_shell 为只读假 shell，仅支持 rg/grep/cat/head/ls/find。部署需要 OPENAI_API_KEY，文档站点通过 OpenClaw ID 登录访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导出脚本生成 docs/source/GitHub 三类 JSONL 检索索引
- 确定性检索+工具循环：search/read/list 与只读 run_shell（支持 rg/grep/cat/head/ls/find）
- GitHub issues/PR 每小时快照刷新，带配额预算、增量恢复与发布校验
- OpenClaw ID OIDC 登录与会话管理

## 适用场景

- 为 OpenClaw 文档站点提供对话式问答入口
- 检索 OpenClaw 源码实现细节与 GitHub 讨论
- 维护 GitHub issues/PR 的可检索快照索引

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Ask Molty answers questions about OpenClaw using documentation, source code, and GitHub discussions. This repository
> L18: The Worker does deterministic candidate retrieval, mounts the best docs/source/GitHub files into a small in-memory 
> L174: The Worker expects `OPENAI_API_KEY` as a Cloudflare Worker secret. The default model is

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/ask-molty 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-27 29 → 2026-12-26 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4faee209d307` · [字段定义](../../DATASET.md)*
