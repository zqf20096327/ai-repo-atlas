# Adolanium/hermes-clinepass

⭐ 22 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Adolanium/hermes-clinepass) · [官网](https://github.com/Adolanium/hermes-clinepass) · 个人维护

**为 Hermes Agent 接入 ClinePass 模型目录的 provider 插件**

面向 Hermes Agent 的模型 provider 插件：通过一个 API key 使用 ClinePass 目录中的模型（Kimi K3、GLM、DeepSeek、MiniMax、Qwen 等）。运行时从 Cline 实时目录读取 clinePass 与 free 模型块，免费模型随上游更新无需升级插件；实时目录请求失败时回退到内置静态表。通过 default_headers 设置 X-Response-Format: openai 头以处理网关非流式响应的嵌套格式，覆盖标题、摘要、compaction 等辅助调用。需 ClinePass 订阅与 app.cline.bot 生成的 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时读取 Cline 实时目录的 clinePass 与 free 模型块，新模型无需更新插件
- 内置 fallback 模型表（ProviderProfile.fallback_models 与 fetch_models()）
- 通过 default_headers 设置 X-Response-Format: openai 头处理非流式/标题/compaction 调用
- 支持 OpenRouter 风格的用量计费模型 id

## 适用场景

- 在 Hermes 中用单一 API key 调用 ClinePass 订阅目录内的多个模型
- 让免费轮换模型通过实时目录自动出现在可选列表中
- 以 config.yaml 或 CLI 参数配置默认 provider 与模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: ClinePass model-provider plugin for Hermes Agent.
> L5: Use ClinePass models (`cline-pass/*`) from Hermes with a normal API key. Includes Kimi K3, GLM, DeepSeek, and the re
> L67: The gateway's generic model listing omits `cline-pass/*` IDs. The plugin reads the `clinePass` and `free` blocks fr

## 星数曲线

```mermaid
xychart-beta
    title "Adolanium/hermes-clinepass 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-16", "2026-12-20"]
    y-axis "stars" 13 --> 23
    line [14, 17, 20, 21, 22, 22]
```

2026-11-21 14 → 2026-12-20 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `20a337333cdf` · [字段定义](../../DATASET.md)*
