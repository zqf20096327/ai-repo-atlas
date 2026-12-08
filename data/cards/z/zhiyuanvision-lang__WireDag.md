# zhiyuanvision-lang/WireDag

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/zhiyuanvision-lang/WireDag) · [官网](https://zhiyuanv.com/wiredag.html) · 组织维护 · 中文 README

**面向 AI Agent 的多语言可视化实验 DAG 流水线工具**

WireDag 将 SQL、Python、C++、Rust、Go、TypeScript、Shell 编写的模块接入同一 YAML 定义的分层实验 DAG，节点间以 Apache Arrow 文件交换数据表；内容寻址缓存实现增量重跑与早期截断，画布按层折叠下钻显示节点状态。内置确定性流水线检查，覆盖整型溢出、归一化穿越、切分未按实体列分组、距离/相似度极性接反等问题，修改建议以 Ghost Diff 形式一键采纳。通过 MCP/插件接入 Claude Code、Cursor、ChatGPT 等 Agent 客户端，数据全程留本机。Node.js 22.13+，付费采用 7 天试用加 Pro 买断制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 DAG 内混连 SQL/Python/C++/Rust/Go/TypeScript/Shell 模块，以 Arrow 文件交换数据
- 内容寻址缓存支持增量重跑与早期截断（early cutoff）
- 确定性检查数据穿越、整型溢出、切分与极性问题，Ghost Diff 一键采纳
- 通过 MCP 与插件接入 Claude Code/Cursor/ChatGPT/Codex 等多个 Agent 客户端

## 适用场景

- 把多语言数据实验模块组织成可增量重跑的 DAG
- 让 Agent 帮我检查流水线里的数据穿越和跨语言 bug
- 在画布上分层管理复杂实验图并查看节点运行状态

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: **Visual Workflow & Experiment DAG for AI agents.** Wire modules written in different languages into a layered exper
> L11: - **One DAG, many languages** — SQL, Python, C++, Rust, Go, TypeScript and Shell modules in the same `*.wiredag.yam
> L31: |**Any MCP client**|Command `npx -y wiredag-mcp@latest mcp` (stdio). Also listed in the official MCP Registry as `i


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f6ce0138a506` · [字段定义](../../DATASET.md)*
