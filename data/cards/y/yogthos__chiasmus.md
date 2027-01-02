# yogthos/chiasmus

⭐ 235 · TypeScript · Apache-2.0 · 推送 2026-10-18 · [GitHub](https://github.com/yogthos/chiasmus) · 个人维护

**给 LLM 接入 Z3/Prolog 形式化验证能力的 MCP 服务器**

以 MCP 服务器形式运行，通过 Z3 SMT 求解器与 SWI-Prolog（prolog-wasm-full，含 clpfd）向语言模型提供形式化验证能力，并基于 tree-sitter 做源码调用图分析。自然语言问题经模板化管线转为形式逻辑，返回带数学确定性的验证结果；支持 RBAC 冲突检测、依赖约束求解、污点路径追踪、死代码与影响分析等。提供 stdio 与 HTTP 两种传输方式，求解在子进程中运行并带崩溃隔离、队列与超时控制，含持久缓存与 PR diff 快照。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Z3 UNSAT 结果附带 unsatCore，Prolog 支持 explain 推导轨迹
- chiasmus_graph 支持 9 种语言的调用图分析（可达性/死代码/影响/分层违规等 16 种）
- 求解器运行在子进程中，崩溃只影响当次调用
- 支持 Mermaid 流程图直接解析为 Prolog 事实，可做 PR diff 与快照对比

## 适用场景

- 用自然语言提问让模型调用 Z3 验证 RBAC 规则是否冲突
- 在 AI 编码助手中做调用图影响分析与死代码检查
- 验证前后端校验逻辑是否一致并给出反例输入

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3: MCP server that gives LLMs access to formal verification via Z3 (SMT solver) and SWI-Prolog (via `prolog-wasm-full`,
> L22: ### Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "yogthos/chiasmus 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 225 --> 236
    line [226, 230, 232, 233, 234, 235, 235]
```

2026-12-04 226 → 2027-01-02 235（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ea9584270caa` · [字段定义](../../DATASET.md)*
