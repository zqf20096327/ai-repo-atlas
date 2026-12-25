# ArgusLabs-ai/ARGUS

⭐ 40 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ArgusLabs-ai/ARGUS) · [官网](https://www.arguslabs.in/) · 组织维护

**LangGraph agent 流水线的静默失败捕获与回放调试工具**

面向 LangGraph agent 开发者的调试/监控工具：通过 attach 到 LangGraph 回调流记录每个节点的返回值，检测上游节点静默丢弃/置空字段导致下游才崩溃的问题，并将错误归因到责任节点。提供 CLI（show/fix/replay/consumers）、pytest 集成与 CI 门禁，可选 LLM 审查（BYOK 自备密钥，无密钥时回退到启发式检测）。遥测只发送运行形状哈希不发数据，默认开启可关闭。处于 Beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- attach() 挂载不改写图代码，基于 LangGraph 回调流记录每节点返回值
- consumers 声明机制实现跨节点的字段读写契约检查
- argus replay 重放运行、fix 生成根因节点修复提示词
- pytest --argus 与 GitHub Action 作为 CI 门禁

## 适用场景

- 排查 agent 流水线中上游静默丢字段、下游才报错的问题
- 在 CI 中拦截不干净的 LangGraph 运行
- 向编辑器 agent 提供调试技能定位 agent 故障根因

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: Your LangGraph pipeline runs fine — no exception. But three nodes later, something crashes with a `KeyError`. The r
> L40: `attach()` returns the app you invoke. Nothing about your graph is patched or
> L65: **No code change at all:** `pytest --argus` records every LangGraph run your tests make and fails a test whose run 

## 星数曲线

```mermaid
xychart-beta
    title "ArgusLabs-ai/ARGUS 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-11-26 37 → 2026-12-25 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f019d15449fb` · [字段定义](../../DATASET.md)*
