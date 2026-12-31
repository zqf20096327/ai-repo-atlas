# KiwiGaze/glm-for-copilot

⭐ 17 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/KiwiGaze/glm-for-copilot) · [官网](https://marketplace.visualstudio.com/items?itemName=yijiazhen-qi.glm-for-github-copilot-chat) · 个人维护

**把 GLM 模型接入 VS Code GitHub Copilot Chat 的扩展**

VS Code 扩展，通过用户自备的 GLM API key 将 GLM-5.4、GLM-5.3、GLM-5.3-Flash/FlashX 等模型加入 Copilot Chat 模型选择器，基于 VS Code Language Model Provider API 实现，无运行时依赖。支持图片输入、agent 模式、tool calling、思考流式输出与 Thinking Effort 调节，支持 z.ai 与 bigmodel.cn 双区域、Coding Plan 订阅与按量 Standard API 两种计费模式，提供用量面板、SecretStorage 密钥保存与自定义模型/端点配置。需 VS Code 1.127+ 与有效的 GitHub Copilot 订阅。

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

- 基于 VS Code Language Model Provider API，无运行时依赖
- 支持 Coding Plan 与 Standard API 两种模式及国际/中国大陆双区域端点
- 用量面板显示会话/周配额、余额与重置倒计时，状态栏提示额度耗尽
- 支持自定义模型、代理 baseUrl 与模型 id 重映射

## 适用场景

- 用已有的 GLM API key 在 Copilot Chat 中调用 GLM 系列模型
- 在 Copilot 对话中粘贴图片并使用多模态模型分析
- 跟踪 GLM Coding Plan 的会话与周配额使用情况
- 通过自定义端点接入代理服务的 GLM 模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Use GLM models in GitHub Copilot Chat with your own API key. The extension adds GLM-5.4, GLM-5.3, GLM-5.3-Flash, an
> L27: The extension uses the VS Code Language Model Provider API and Node.js built-ins. It has no runtime dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "KiwiGaze/glm-for-copilot 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `24cbc7043b90` · [字段定义](../../DATASET.md)*
