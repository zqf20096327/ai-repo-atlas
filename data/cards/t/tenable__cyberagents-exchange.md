# tenable/cyberagents-exchange

⭐ 28 · Python · 推送 2026-12-23 · [GitHub](https://github.com/tenable/cyberagents-exchange) · [官网](https://exchange.tenable.com) · 组织维护

**网络安全 AI agent 的社区开源目录：发现、分享与链式编排**

该仓库是 CyberAgents Exchange 的内容源，本身是目录而非代码托管：条目以 markdown 文件形式收录 agents、skills、MCP servers、playbooks 四类内容的元数据，实际代码存于贡献者各自的 GitHub 仓库。贡献者通过 PR 提交条目，validator.py 自动校验必填字段与受控词表，两名维护者复审后发布到 exchange.tenable.com 网站，并提供 llms.txt 与 /api/index.json 机器可读索引。由 Tenable 的 Agentic AI Accelerator 团队维护，定位为厂商中立、免费开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引 agents/skills/MCP servers/playbooks 四类安全 AI 内容
- 仅收录元数据，代码始终从作者仓库直接获取
- PR 自动触发 validator.py 校验，双维护者复审
- 提供 llms.txt 与 JSON/JSONL 机器可读索引供 AI agent 读取

## 适用场景

- 安全团队在此发现可复用的开源安全 AI agent
- 把自己的安全 agent/skill/MCP server 提交收录获得曝光
- 将多个 agent 通过 playbook 链成端到端安全流程

## 场景标签

`精选清单` `网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: This repository is the content source for the CyberAgents Exchange — a community directory of open-source AI agents
> L24: CyberAgents Exchange is a directory, not a code host. **Listing metadata lives here — the actual agent code lives i
> L108: CyberAgents Exchange is built and maintained by Tenable's Agentic AI Accelerator practice. Tenable provides the pl

## 星数曲线

```mermaid
xychart-beta
    title "tenable/cyberagents-exchange 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 27, 28, 28]
```

2026-11-25 24 → 2026-12-24 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f65825f5ca9a` · [字段定义](../../DATASET.md)*
