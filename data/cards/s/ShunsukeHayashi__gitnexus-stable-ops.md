# ShunsukeHayashi/gitnexus-stable-ops

⭐ 10 · Python · MIT · 推送 2026-08-14 · [GitHub](https://github.com/ShunsukeHayashi/gitnexus-stable-ops) · [官网](https://www.miyabi-ai.jp) · 个人维护

**让 AI Agent 在大规模代码库上稳定运行 GitNexus 的运维工具包**

围绕 GitNexus 代码知识引擎的生产运维工具包：通过固定二进制路径解决版本漂移，自动检测并保留嵌入防止丢失，默认跳过脏工作区，impact 命令失败时回退到上下文分析。提供 gni CLI 包装器、doctor 诊断、冒烟测试、批量/定时重建索引脚本及 git hook 自动索引，支持 Docker 与 cron 部署，v1.3.0 起可索引 agent、skill、集群拓扑等实体并按 token 级别渐进注入 LLM 上下文。依赖 Bash/Git/jq/Python/Node.js，作者公司另提供企业支持服务。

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

- 固定 $GITNEXUS_BIN 消除 CLI 与 MCP 版本漂移
- 重建索引时自动检测并保留已有嵌入
- impact 失败时回退为上下文 JSON 分析
- Agent Context Graph 按 3 级 token 预算渐进注入上下文

## 适用场景

- AI Agent 修改代码前查询影响面，避免破坏未知调用方
- 用 cron 定时批量重建多个仓库的代码知识图
- 在 CI/CD 中对 PR 做影响分析
- 为多 agent 系统索引 agent/skill/集群拓扑做上下文注入

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L6: `gitnexus-stable-ops` is a production ops toolkit that keeps GitNexus running reliably across 25+ repositories — zer
> L60: ## How AI Agents Use This
> L84: |`bin/gni`|Production CLI wrapper — readable output, cypher stderr capture, impact fallback|

## 星数曲线

```mermaid
xychart-beta
    title "ShunsukeHayashi/gitnexus-stable-ops 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `9f55338af878` · [字段定义](../../DATASET.md)*
