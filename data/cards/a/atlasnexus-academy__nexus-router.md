# atlasnexus-academy/nexus-router

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/atlasnexus-academy/nexus-router) · [官网](https://atlasnexus.gumroad.com) · 个人维护 · 中文 README

**为 AI Agent 提供确定性关键词上下文注入的路由器**

零依赖的 Python 上下文路由器：用 Git 友好的 Markdown 卡片与确定性关键词匹配替代整块常驻规则文件与向量检索，注入内容可追溯。三层架构：常驻 POLICY.md 固定在 prompt 前缀以提升 prompt cache 命中、SessionStart 加载会话状态、调用前扫描最近一轮对话（扫描深度 2），带词边界保护、路径剥离、去重与每轮 token/卡片上限。通过 JSON stdin/stdout 钩子接入 Agent IDE/运行时。核心 MIT 许可，另提供两个付费扩展包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部依赖，纯 Python 标准库运行
- 确定性关键词路由，注入内容可追溯、可调试
- 三层架构设计针对 prompt cache 前缀命中优化
- 作者自测会话报告 91.5–93.5% 缓存命中率

## 适用场景

- 给多 Agent 团队共享一套 Markdown 规格与知识卡片
- 替代向量数据库做可预测的知识注入
- 降低长会话中常驻规则文件的 token 开销

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Zero-dependency, deterministic Scan-Depth-2 Context Router for AI Agents.**
> L24: 3. **Layer 3 — `nexus_router.py` (PreInvocation · Scan Depth 2)**:
> L35: 4. Wire `hooks.json` into your Agent IDE / runtime (supports `SessionStart` and `PreInvocation` JSON stdin/stdout h

## 星数曲线

```mermaid
xychart-beta
    title "atlasnexus-academy/nexus-router 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3e9125f7a864` · [字段定义](../../DATASET.md)*
