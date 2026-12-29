# BrainerVirus/opencode-commandcode

⭐ 13 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/BrainerVirus/opencode-commandcode) · [官网](https://www.npmjs.com/package/@brainervirus/opencode-commandcode) · 个人维护

**OpenCode 插件：经 Command Code Provider API 统一调用多模型**

面向 OpenCode V2 的 Command Code API 提供商插件：通过单一 API key 接入 Claude、GPT、Gemini、DeepSeek、Qwen、Kimi、GLM 等模型。CI 定期从 command-code npm 包中解析模型目录并打包进 models.json，运行时无需本地 CLI；按各模型 supported_endpoints 决定路由（Anthropic Messages / Chat Completions / Responses），提供推理强度变体、按模型 ZDR 数据保留、会话亲和头与分级上下文定价元数据。限制：仅限有 Provider API 权限的账户，$1 Go 计划返回 403；API 仅接受文本与图像输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包的 models.json 作为运行时目录，CI 定期自动刷新，无需本地 command-code CLI
- 按模型 supported_endpoints 进行路由：Claude 走 Anthropic Messages，其余优先 Chat Completions
- ZDR 模型默认开启零数据保留（x-cmd-zdr 头），支持每模型覆盖
- 免费模型显示 (Free) 后缀；缺失价格时 manifest 标记 degraded

## 适用场景

- 在 OpenCode 中用一个 API key 调用 Command Code 提供的多家模型
- 需要模型定价、上下文限制、弃用状态等目录元数据同步
- 需要按模型强制零数据保留或会话亲和的接入场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Command Code API provider for opencode. Use Claude, GPT, Gemini, DeepSeek, Qwen, Kimi, GLM, MiniMax, Step, and other
> L22: - Requires **OpenCode V2**. The `setup()` plugin registers provider/model transforms and a key/env integration for 

## 星数曲线

```mermaid
xychart-beta
    title "BrainerVirus/opencode-commandcode 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-23", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `88eaabea064e` · [字段定义](../../DATASET.md)*
