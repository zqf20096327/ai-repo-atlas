# mohamed-abdelsattar92/codetrail

⭐ 10 · Python · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/mohamed-abdelsattar92/codetrail) · 个人维护

**为新成员与编程代理生成随代码演进的代码库导览指南**

Codetrail 读取本地 git 仓库，维护一份随代码变更增长的导览指南：为人类提供概念页、引导路径、理解检查、变更摘要与过期提示；为编程代理提供仓库地图、分区简报和只读 MCP 工具服务器（codetrail mcp）。机制上用确定性抽取器解析代码为事实，助手仅基于事实撰写解释，理由标注 documented 或 inferred。运行在本机、不写入仓库，使用用户已有的 Claude/ChatGPT 订阅或免费本地模型，付费动作先显示用量估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为代理提供地图与分区简报，经只读 MCP 工具服务器（codetrail_map/brief/page/changes 四个工具）供 Claude Code、Codex 自行启动调用
- 确定性抽取器解析仓库为事实，理由标注 documented（引文并核对）或 inferred
- 从 git 计算的落后信号、变更摘要与页面过期提示，无需助手调用
- 每次付费动作先展示 token 与费用估算

## 适用场景

- 刚加入团队时按引导路径系统了解代码库
- 离开一段时间后一次更新了解期间发生了什么变化
- 团队接管或交接项目时让成员基于同一份指南建立共同认知
- 让编程代理在任务开始前直接获得仓库地图与简报

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L80: |🔌|**`codetrail mcp`**|A read-only tool server Claude Code and Codex start themselves. It listens on no port, write
> L114: It prints two commands, one for Claude Code and one for Codex, that you run to register `codetrail mcp`, Codetrail

## 星数曲线

```mermaid
xychart-beta
    title "mohamed-abdelsattar92/codetrail 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5 --> 11
    line [6, 7, 10, 10]
```

2026-10-29 6 → 2026-12-30 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a0bb87e92c25` · [字段定义](../../DATASET.md)*
