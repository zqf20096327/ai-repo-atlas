# ellivien/ellivien-three-tier-context

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ellivien/ellivien-three-tier-context) · 个人维护

**AI 伴侣应用的 provider 中立三级上下文窗口参考实现**

为 companion portal 提供的上下文管理模式参考实现：将对话分为三级——近 8 条直发主模型、按需触发低成本辅助模型抽取近 30 条事实、显式请求后检索全线程封顶转录，并每 30 条生成滚动摘要随窗口发送。仓库只提供纯上下文选择与 prompt 构建函数和一个服务端 OpenAI 示例，不含存储、鉴权、向量记忆或托管服务；窗口、上限、触发条件与模型均可配置。无运行时依赖，npm 测试无网络调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级结构：近 8 条直发/低成本辅助抽取/显式全线程检索
- 每 30 条消息由辅助模型更新滚动摘要
- provider 中立：辅助模型可换用其他 provider
- 无运行时依赖，复制 src/index.cjs 即可集成

## 适用场景

- 为 AI 伴侣类应用控制长对话的 token 成本
- 在不重发全量历史的情况下实现回看功能
- 按参考模式自行集成上下文管理边界

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24: context-selection and prompt-building functions plus a server-side OpenAI
> L39: high-volume work. The helper model is configurable; adopters may use another
> L44: No runtime dependency is required. Copy `src/index.cjs` into a server-side or

## 星数曲线

```mermaid
xychart-beta
    title "ellivien/ellivien-three-tier-context 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-22", "2026-12-27"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-10 18 → 2026-12-27 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a634a0659911` · [字段定义](../../DATASET.md)*
