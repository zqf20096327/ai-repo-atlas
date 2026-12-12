# avasol/aedelgard-core

⭐ 3 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/avasol/aedelgard-core) · [官网](https://aedelgard.com) · 个人维护

**本地优先的持久化 AI 记忆与治理架构，记忆归用户所有**

Aedelgard 将对话记录、时序知识图谱、项目走廊、可复用技能与执行前安全检查等记忆资产以开放格式保存在用户本地，运行思考的模型作为可随时更换的组件。机制包括 ChromaDB+SQLite 的本地记忆库、跨模型 prompt 缓存结构、Worker Drone 沙箱化委派、基于 Scars 的执行前拦截，以及带 SHA-256 校验的 G1 记忆评测证据包。提供 Windows/macOS/Linux 安装包、Docker 与 Python 3.12+ 源码三种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆本地存储于 ChromaDB + SQLite 知识图谱，语义召回在本机运行
- 支持 Anthropic/Gemini/OpenAI/Mistral 等多供应商及本地 OpenAI 兼容端点，中途可换模型
- Scars 与执行前安全门机制约束未来 agent 行为
- 记忆以纯文本可读的 zip 归档导出，格式 CC BY 4.0

## 适用场景

- 在本地持久管理跨会话的 AI 记忆与知识图谱
- 在多个模型供应商之间切换而不丢失记忆
- 让 agent 在沙箱中委派代码侦察与实现任务
- 以 Obsidian 兼容格式归档决策与审计记录

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L122: |`harness/`|Core agent loop, multi-provider prompt caching, MemPalace bridge, Compass, Spills, Scars, Skills, Work
> L51: - **Use the model you choose.** Anthropic, Google Gemini, OpenAI, Mistral, Berget, Nebius, or

## 星数曲线

```mermaid
xychart-beta
    title "avasol/aedelgard-core 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `4ca054bea05d` · [字段定义](../../DATASET.md)*
