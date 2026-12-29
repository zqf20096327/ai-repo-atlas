# LucaTomei/alexa-ai-bridge

⭐ 4 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/LucaTomei/alexa-ai-bridge) · 个人维护

**让 Echo 音箱接入任意大模型对话与家居控制的桥接服务**

自托管 Web 服务与 Alexa 自定义技能的组合：将 Echo 的语音请求转发给用户选择的 LLM（Anthropic Messages API 或 OpenAI 兼容 API），支持多轮记忆、实时网页搜索、语音创建 Home Assistant 自动化，并在服务端代码层强制安全规则（锁/警报类设备禁止控制、多房间操作需口头确认）。含管理页面、四种通知渠道、测试套件与端到端脚本。限制：技能运行于开发模式，仅限开发者账号的 Echo 设备；句子须以约 170 个引导短语开头；家用控制需模型支持 tool calling。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Anthropic API 与 OpenAI 兼容 API 覆盖多家模型提供商，切换模型改三行 .env
- 最多四个备用模型的 fallback 链与优雅降级（无工具/带 <think> 标签的响应自适应）
- 超过 Alexa 约 8 秒时限的异步应答机制（后台继续生成，'so?' 取回结果）
- 安全规则写在代码而非提示词中：锁、门、警报、脚本永不可控

## 适用场景

- 用 Echo 与 Claude/GPT/Gemini 等模型自由对话
- 本地运行 Ollama 模型实现无 API 费用的语音助手
- 通过语音安全地控制灯光、窗帘、空调等家居设备
- 口述创建 Home Assistant 自动化（需确认后执行）

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L23: It is a small self-hosted web service plus an Alexa custom skill. You get real back-and-forth conversations, not
> L50: - 🤖 **Any model, any provider**: the Anthropic Messages API and the OpenAI-compatible Chat Completions API

## 星数曲线

```mermaid
xychart-beta
    title "LucaTomei/alexa-ai-bridge 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `bd2090be525f` · [字段定义](../../DATASET.md)*
