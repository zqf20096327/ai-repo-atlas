# divyaravitech/FoundationModelsKit

⭐ 10 · Swift · MIT · 推送 2026-12-16 · [GitHub](https://github.com/divyaravitech/FoundationModelsKit) · 组织维护

**面向 iOS/macOS 开发者的隐私敏感度模型路由 Swift 库**

Swift 库，按请求的敏感度等级将提示路由到端侧 Apple Intelligence 或云端模型：`.high` 仅端侧且不可回退，`.medium`/`.low` 可升级至 PCC 或第三方云。内置四个后端（端侧、Anthropic、OpenAI、Gemini、Mock），统一 streaming、重试退避、会话历史自动压缩持久化、工具调用循环与响应质量评估套件。零依赖，基于 URLSession 与 Swift 6 严格并发。要求 Swift 6 与各平台基础版本；端侧后端另需 macOS 26/iOS 26 及 Apple Intelligence 硬件。PCC 中间层已测试但需自行接入后端。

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

- 按敏感度三级路由：`.high` 强制端侧，失败即报错不升级
- 四类后端统一接口，支持 streaming、工具调用与重试退避
- 会话历史自动压缩并在应用重启后保留
- 零依赖策略，Swift 6 严格并发

## 适用场景

- 医疗笔记等敏感内容只在设备端处理的应用
- 同一应用按隐私开关动态选择端侧或云端模型
- 测试中用 Mock 后端录制并回放模型调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Route prompts to on-device or cloud models based on how sensitive they are.
> L124: ## Backends
> L142: All three cloud backends are plain `URLSession`. No dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "divyaravitech/FoundationModelsKit 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `66432c749363` · [字段定义](../../DATASET.md)*
