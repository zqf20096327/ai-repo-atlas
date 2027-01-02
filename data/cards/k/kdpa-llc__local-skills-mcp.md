# kdpa-llc/local-skills-mcp

⭐ 43 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kdpa-llc/local-skills-mcp) · 组织维护

**为 MCP 客户端提供按需加载本地 SKILL.md 技能库的服务器**

一个 Model Context Protocol 服务器，管理 SKILL.md 格式的本地技能文件夹，供多个 agent 共享指令；提供搜索（支持 Unicode 关键词与拼写容错）、分页浏览、技能校验（--check）、文件分页读取、目录覆盖优先级规则等机制。通过 stdio 通信，支持 Claude Code 以 / 命令原生调用（--native-skills）、prompt 菜单（--prompts）与资源附加（--resources），支持 --watch 变更通知。需 Node.js 22+，通过 npm 全局安装或源码构建。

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

- SKILL.md 技能目录的搜索、分页与按需加载
- --check 离线校验与覆盖副本判定
- --native-skills 使 Claude Code 以 / 命令直接运行共享技能
- 目录优先级与项目级覆盖共享技能机制

## 适用场景

- 团队把公共 prompt 技能集中在一个目录供多个 agent 复用
- 在 Claude Code 中把共享技能当作斜杠命令运行
- 项目用同名技能覆盖团队通用技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L34: Local Skills MCP is a [Model Context Protocol][mcp-protocol] server for folders of
> L3: **Find local skills, load instructions on demand, and browse their reference files from any MCP client.**

## 星数曲线

```mermaid
xychart-beta
    title "kdpa-llc/local-skills-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-04 43 → 2027-01-02 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `313ecfda7b9b` · [字段定义](../../DATASET.md)*
