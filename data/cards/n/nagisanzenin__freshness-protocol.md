# nagisanzenin/freshness-protocol

⭐ 12 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/nagisanzenin/freshness-protocol) · 个人维护

**面向编码 agent 的时效性校验协议与基准**

提供一个约 900 token、无基础设施依赖的 agent 技能（Agent Skill），用于在编码任务中按「波动性×严重度」矩阵决定哪些事实需查询官方 registry（PyPI/npm/endoflife.date 等）、哪些永不查询；含 5 层工具路由梯与离线降级模式，适配 Claude Code、Gemini、Cursor 等多种 harness。附带 48 会话/160 评估的基准与评分脚本（仅 Python 标准库）。模型无关，不接入任何推理通道，本身不产出模型输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- V0–V4 × S0–S4 的波动性×严重度决策矩阵，使用动态日期标签避免协议自身过期
- 5 层工具路由：lockfile → 直连 registry JSON API → MCP → 网页搜索 → 离线标注 UNVERIFIED
- 7 个平台规则文件（Cursor/Windsurf/Cline/Copilot 等）与手动 Agent Skill 安装方式
- 内置基准复现脚本，零外部依赖（Python 3 标准库）

## 适用场景

- 让编码 agent 在写依赖代码前直连 registry 核对版本与 EOL
- 为团队规范 agent 对 CVE、LTS、法规类事实的验证流程
- 复现/扩展 LLM 时效性衰减的基准评测

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L4: A model-agnostic, rot-proof temporal verification protocol & Agent Skill for any LLM and coding harness.
> L43: Not every fact deserves a live lookup. `FRESHNESS-PROTOCOL` decouples **how fast truth decays** (`V0–V4`) from **pr
> L94: |**Manual Agent Skill**|Copy `skills/freshness-protocol/` into `.agents/skills/freshness-protocol` or `~/.agents/sk

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/freshness-protocol 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-24"]
    y-axis "stars" 2 --> 13
    line [3, 7, 9, 11, 12, 12]
```

2026-12-04 3 → 2026-12-24 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `02c57e558ad9` · [字段定义](../../DATASET.md)*
