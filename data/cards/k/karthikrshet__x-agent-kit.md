# karthikrshet/x-agent-kit

⭐ 4 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/karthikrshet/x-agent-kit) · [官网](https://github.com/karthikrshet/x-agent-kit#readme) · 个人维护

**为开源开发者把仓库动态转化为 X 每日帖子的 agent 工具包**

面向 X (Twitter) 的自动化工具包：读取仓库的提交、release、笔记与 LinkedIn 导出，由 13 个技能与 8 个 agent 生成针对 Basic（280 字符/线程）与 Premium（25,000 字符）两种账号格式的帖子，经校验器拦截违规格式、评分器标记弱钩子后，通过 GitHub Actions 每日定时发布或以 review 模式 PR 供人工批准。默认 dry run。接入方式包括 Claude Code 插件、MCP server（13 工具/9 提示）、任意模型 API 的 bridge 脚本、纯系统提示词，以及不依赖 LLM 的模板路径。发布需 X 开发者账号 API 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 提供 13 工具与 9 提示词，可在任意 MCP 客户端使用
- 支持 Basic 与 Premium 账号两种格式，含校验器与评分器
- 每日 autopilot 支持自动与 review-PR 两种模式，默认 dry run
- 可无 LLM 运行（内置模板 + GitHub Action 发布 release 公告）

## 适用场景

- 开源维护者自动把 GitHub release 转成公告帖
- 独立开发者从日常提交持续产出 build-in-public 内容
- 通过 review 模式 PR 审批每日帖子计划
- 把 LinkedIn 导出内容改写为 X 原生格式

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: It turns your commits, releases, notes and LinkedIn posts into hooked, validated posts for basic and Premium account
> L95: You get 13 skills, 8 agents, 6 slash commands and the MCP server. Claude Code asks for your X keys and stores them 
> L222: 1. **MCP server:** 13 tools, 9 growth prompts, and every skill as a readable resource, in any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "karthikrshet/x-agent-kit 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `92e8f8cc26c0` · [字段定义](../../DATASET.md)*
