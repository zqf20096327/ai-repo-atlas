# ArgusLabs-ai/ARGUS

⭐ 39 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ArgusLabs-ai/ARGUS) · [官网](https://www.arguslabs.in/) · 组织维护

**捕获 AI agent 流水线静默失败的调试与监控 CLI**

面向 LangGraph 流水线的失败检测工具：通过 attach() 挂接已编译图，记录每个节点返回的 update，在节点静默丢弃字段、写入空值、工具报错时把失败定位到责任节点而非下游崩溃处。支持 consumers 声明字段读取契约、subgraph 同名节点区分、pytest --argus 与 CI 门禁（GitHub Action）、运行回放与修复提示生成。默认启发式检测，配置 BYOK key 后启用 LLM judge 与运行审查。提供 shape-only 遥测且可关闭，完整数据上云需显式开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录节点 update 以定位静默失败的责任节点
- consumers 声明实现长距字段契约与空白字段检测
- pytest --argus 与 argus check last 作为 CI 门禁
- BYOK 接入 OpenAI/Anthropic/Google，无 key 时回退启发式

## 适用场景

- LangGraph agent 上线前捕获字段被静默丢弃的失败
- 在 CI 中把不干净的 agent 运行作为测试失败拦截
- 回放失败运行并生成针对根因节点的修复提示

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: **Catch silent failures in AI agent pipelines before production.**
> L41: rewritten — ARGUS rides LangGraph's own callback stream. See
> L65: **No code change at all:** `pytest --argus` records every LangGraph run your tests make and fails a test whose run 

## 星数曲线

```mermaid
xychart-beta
    title "ArgusLabs-ai/ARGUS 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-19 37 → 2026-12-18 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bbb8a1ef6bce` · [字段定义](../../DATASET.md)*
