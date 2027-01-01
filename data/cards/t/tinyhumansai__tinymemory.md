# tinyhumansai/tinymemory

⭐ 15 · Rust · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/tinyhumansai/tinymemory) · 组织维护

**为 agent 提供统一接口的记忆系统库**

以 Rust workspace 组织的记忆层：通过 MemoryEngine 合约将底层存储引擎路由到标准化接口，提供 recall（合成带引用的回答）、fetch（关键词/向量/混合检索）、store（带类型元数据的摄取）三类操作及 list/forget/explore/get 等周边。内置按 token 预算编译的 context.md、AgentMemory 每回合生命周期钩子（pre_turn/post_turn）、namespace 树做租户隔离。默认集成 CortexDB 引擎，可按 feature 启用文档转换、网络读取、PII 清洗等。未发布到 crates.io，需以 git 固定 tag 引入；许可证为 GPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 MemoryEngine 合约下可插拔记忆引擎，按 feature 启用
- recall/fetch/store 三操作加 token 预算的 context.md 编译
- AgentMemory 提供 pre_turn/post_turn 的 agent 回合生命周期
- namespace 树实现按租户/agent 的记忆隔离与 v1 工作区可续迁移

## 适用场景

- 为自建 agent 循环接入标准化的记忆读写接口
- 在多租户或多个 agent 间隔离各自的记忆空间
- 为会话开头编译 token 预算内的记忆上下文
- 将旧版嵌入式 TinyCortex 工作区迁移到新引擎

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: The memory layer for TinyHumans agents: **recall, fetch and store** over
> L19: - **Integrating an agent:** `docs/integration.md` is
> L62: Nothing is published to crates.io. Take the crates you need by git, pinned to

## 星数曲线

```mermaid
xychart-beta
    title "tinyhumansai/tinymemory 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-30", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3570ccdd9c27` · [字段定义](../../DATASET.md)*
