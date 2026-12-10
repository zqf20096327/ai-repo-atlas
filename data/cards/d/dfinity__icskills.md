# dfinity/icskills

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/dfinity/icskills) · [官网](https://skills.internetcomputer.org) · 组织维护

**面向 ICP 开发的 Agent 可读技能文件库，减少 AI 幻觉**

DFINITY 维护的 Internet Computer（ICP）开发技能文件集合：每个能力对应一个自包含的 markdown SKILL.md，包含前置库版本、常见陷阱、可复制的实现代码、部署测试与验证命令，供 AI 编码 agent 在构建 canister 时按需读取。提供 llms.txt、Agent Skills Discovery RFC v0.2.0 发现索引、zip 下载与 SHA-256 digest 校验；带 LLM-as-judge 的逐技能评估脚本；社区技能与官方技能分开展示。当前处于开发中，内容由 DFINITY 工程师审阅签署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个技能为含陷阱、实现代码与验证命令的自包含 markdown 文件
- llms.txt 与 Agent Skills Discovery RFC v0.2.0 机器可读索引，附 SHA-256 digest 可复现下载
- LLM-as-judge 逐技能评估，对比有/无技能的 agent 输出
- 支持 Claude Code、Cursor、Windsurf、Copilot 等支持 skills 的 agent

## 适用场景

- 让 AI 编码 agent 正确调用 ICP API 与 canister 开发流程
- 为项目引入 ckbtc、EVM RPC、HTTPS outcalls 等领域的 agent 技能
- 编写并评估面向 agent 的 ICP 技能文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Structured, agent-readable skill files for every Internet Computer capability. Your AI reads the skill. It builds co
> L15: Each skill is a single markdown file containing everything an agent needs to build correctly:

## 星数曲线

```mermaid
xychart-beta
    title "dfinity/icskills 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-12-04", "2026-12-05", "2026-12-10"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-11 39 → 2026-12-10 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7c2f57c2aa75` · [字段定义](../../DATASET.md)*
