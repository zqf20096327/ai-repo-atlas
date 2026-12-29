# codewith-aditya/agy-bridge

⭐ 15 · Go · MIT · 推送 2026-11-18 · [GitHub](https://github.com/codewith-aditya/agy-bridge) · 个人维护

**把 Google Antigravity 接到任意 OpenAI 兼容模型的协议转换代理**

Go 编写的单一静态二进制代理：利用 Antigravity CLI/IDE 的端点覆盖机制，将 Gemini v1beta 与 Cloud Code v1internal 请求翻译为 OpenAI /chat/completions 格式，支持流式 SSE 重组、1:1 工具调用映射与模型 ID 映射；Cloud Code 路由仅重定向生成请求，登录/目录/配额按原样转发给 Google。标准库实现、无第三方依赖。限制：IDE 仍需 Google 登录，附件仅支持内联图片，厂商专有字段被忽略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双协议转换：Gemini v1beta（CLI）与 Cloud Code v1internal（IDE/hub）→ OpenAI 兼容接口
- 支持流式 SSE 重组与完整工具调用映射，含 functionResponse call id 合成
- 选择性代理：登录、模型目录、配额调用按原样转发 Google
- 单一静态二进制，覆盖 Linux/macOS/Windows，无第三方依赖

## 适用场景

- 用自己的 API key 和模型配额运行 Antigravity CLI/IDE
- 把 Antigravity 接入 OpenRouter/Groq 或本地 vLLM/Ollama 等自建网关
- 通过 MODEL_MAP 把 Gemini 模型 ID 映射到任意上游模型

## 场景标签

 · 领域:LLM 基础设施/代理网关

## 证据(README 行号)

> L7: Cloud Code API; both accept an endpoint override. `agy-bridge` sits on that override and translates
> L8: the Gemini wire format into an OpenAI-compatible one, including streaming and full tool calling.
> L29: - **Two protocols, one binary.** Public Gemini (`v1beta/models/{model}:generateContent`) for the CLI,

## 星数曲线

```mermaid
xychart-beta
    title "codewith-aditya/agy-bridge 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-15", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2d502fa55ba8` · [字段定义](../../DATASET.md)*
