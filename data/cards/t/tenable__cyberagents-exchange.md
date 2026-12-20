# tenable/cyberagents-exchange

⭐ 27 · Python · 推送 2026-12-18 · [GitHub](https://github.com/tenable/cyberagents-exchange) · [官网](https://exchange.tenable.com) · 组织维护

**面向安全团队的网络安全 AI agent 社区目录**

CyberAgents Exchange 是由 Tenable 维护的社区目录仓库，收录开源 AI agent、技能、MCP server 与多 agent playbook 四类内容；目录本身不托管代码，仅以 markdown 列表形式索引贡献者自有仓库中的实际项目。贡献通过 PR 提交，由 validator.py 自动校验字段与受控词表，再经两名维护者人工评审后发布到网站；提供 llms.txt 与 /api/index.json 机器可读索引供 agent 消费。运行本地校验器需 uv。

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

- 索引 agents/skills/mcp-servers/playbooks 四类安全内容
- validator.py 自动校验必填字段与受控词表
- 提供 llms.txt 与 /api/index.json JSONL 机器可读索引
- PR 提交 + 双维护者评审的收录流程

## 适用场景

- 为安全团队查找可复用的开源 AI 安全 agent
- 把自己的安全 agent 提交到社区目录获得曝光
- 让 AI agent 通过 JSONL 索引批量读取目录内容

## 场景标签

`精选清单` `网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: This repository is the content source for the CyberAgents Exchange — a community directory of open-source AI agents
> L24: CyberAgents Exchange is a directory, not a code host. **Listing metadata lives here — the actual agent code lives i

## 星数曲线

```mermaid
xychart-beta
    title "tenable/cyberagents-exchange 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-21 24 → 2026-12-20 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a3f89daaaa8a` · [字段定义](../../DATASET.md)*
