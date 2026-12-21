# Forkit-Dev-Core/Forkit_Dev

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Forkit-Dev-Core/Forkit_Dev) · 组织维护

**为 AI 模型与 Agent 提供可验证护照身份层的开源工具**

forkit-core 为 AI 模型与 Agent 提供本地优先的护照身份层：由稳定字段确定性派生 SHA-256 的 passport_id，附带来源链接、工件哈希与谱系记录（base_model/parent_agent 链）。提供 Python SDK、Typer CLI、本地 JSON 注册表（可重建 SQLite 索引）、本地 HTTP 服务与 GitHub CI 校验路径，支持 LangGraph/LangChain/OpenClaw 适配器及 Hugging Face 模型卡导出。README 声明其非安全或合规认证，PyPI 尚未上线，需从仓库安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性 passport_id：相同输入产出相同 ID，工件或创建者变更则 ID 变化
- 本地 JSON 注册表加可重建 SQLite 索引，无需托管服务
- GitHub CI 校验：JSON schema 验证与确定性 id 一致性检查
- 提供 LangGraph、LangChain、OpenClaw 适配器与自托管同步桥

## 适用场景

- 为团队内的模型与微调版本建立稳定身份与谱系记录
- 在 GitHub CI 中校验提交的护照文件未被篡改
- 通过自托管 sync 在多个本地注册表之间同步护照

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L28: AI models and agents often move across repos, tools, teams, and runtimes without stable identity, lineage, or verif
> L77: - a local-first SDK, CLI, registry, and CI validation path
> L110: - Deterministic `ModelPassport` and `AgentPassport` records

## 星数曲线

```mermaid
xychart-beta
    title "Forkit-Dev-Core/Forkit_Dev 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-22 20 → 2026-12-21 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6c1a0ded76b5` · [字段定义](../../DATASET.md)*
