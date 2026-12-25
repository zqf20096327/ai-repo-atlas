# victormunoz-sec/hebbmesh

⭐ 36 · JavaScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/victormunoz-sec/hebbmesh) · 个人维护

**面向 AI Agent 的零推理记忆引擎：纯 Markdown 上做确定性检索**

基于纯 Markdown 文件与 Node 原生 node:sqlite 的 Agent 记忆引擎：写入时用 `| sem:` 后缀注入同义词实现语义召回，检索走 Hebbian 激活传播与 3D A* 跨主题桥接，全程 0 嵌入模型、0 LLM 调用、0 外部依赖，CPU 查询延迟 <6 ms。内置隐私防火墙隔离 private_vault.md 节点，提供 CLI、3 行 Node.js 嵌入方式及 Claude Code/Cursor 等 Agent 的 hook 集成示例。附带 LoCoMo-10 等基准的可复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零嵌入/零 LLM 调用的确定性检索，CPU 查询 <6 ms
- 写入时 `| sem:` 同义词播种替代 embedding 模型
- private_vault.md 图级隐私防火墙（激活传播与 A* 前置排除）
- 提供 CLI 与 3 行 Node.js 嵌入接口及 Agent hook 集成文件

## 适用场景

- 给 Claude Code/Cursor 等 Agent 加装长期记忆而不引入向量数据库
- 在离线/内网环境中以纯 Markdown 管理工程经验与规则记忆
- 在两个不相关主题间查找隐含的知识关联路径

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: > **What is HebbMesh?** Most AI agent memory stacks either dump raw Markdown into your prompt (burning tokens) or fo
> L71: const mem = activateNetwork('./my-memory', userMessage, { topK: 5 });
> L29: **Requirements:** Only **Node.js >= 22.5** (uses built-in `node:sqlite`). **No `npm install`, no Docker, no API key

## 星数曲线

```mermaid
xychart-beta
    title "victormunoz-sec/hebbmesh 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-25"]
    y-axis "stars" 1 --> 39
    line [4, 8, 11, 12, 15, 20, 30, 33, 34, 35, 36, 36]
```

2026-11-26 4 → 2026-12-25 36（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0e8438db09c1` · [字段定义](../../DATASET.md)*
