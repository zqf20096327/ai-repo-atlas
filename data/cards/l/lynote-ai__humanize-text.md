# lynote-ai/humanize-text

⭐ 3,473 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lynote-ai/humanize-text) · [官网](https://lynote.ai/ai-humanizer) · 组织维护 · 中文 README

**开发者用的开源 AI 文本人性化改写管道，含完整步骤追踪**

将 AI 生成的文本重写为更自然的散文的开源管道：两次高温 LLM 改写叠加两次跨翻译引擎的远距离语言跳转（中→日→芬→英），每一步可追踪并以 JSON 输出。默认用 DeepSeek，支持任意 OpenAI 兼容端点，需自备 LLM 与 Niutrans API key。提供 Python CLI、n8n 无代码工作流、Docker 三种运行方式；另有托管版与商业 API（按输入字数计费）。README 明确声明不保证绕过检测器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 步管道：2 次 LLM 改写 + 2 次多引擎机器翻译，全程步骤可追踪
- 支持 standard/advanced/focus 三档处理强度，focus 含检测引导反馈环
- 开源结构优先训练数据管道（SFT→KTO），含策略、测试与演示记录
- 三种运行方式：Python CLI、n8n 工作流、Docker 自托管 REST 端点

## 适用场景

- 把 AI 起草的文稿改写得更自然、保留关键信息
- 自托管 REST 端点批量处理改写请求
- 用 n8n 无代码流程接入现有自动化
- 研究 AI 文本的结构级改写与训练数据构建方法

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Open-source AI humanizer: rewrite AI-generated drafts into natural, human-sounding prose — and see every step it t
> L52: The open pipeline combines two LLM rewrites with two machine-translation hops across distant languages and differen
> L46: - **Runs end-to-end with your own keys.** DeepSeek (default), OpenRouter, Atlas Cloud, OrcaRouter, LiteLLM, or any 

## 星数曲线

```mermaid
xychart-beta
    title "lynote-ai/humanize-text 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3438 --> 3530
    line [3448, 3486, 3497, 3500, 3506, 3511, 3512, 3513, 3516, 3520, 3516, 3522, 3523, 3477, 3445, 3449, 3453, 3455, 3451, 3455, 3461, 3466, 3467, 3473, 3471, 3473]
```

2026-11-07 3,448 → 2026-12-07 3,473（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `5be6204bd078` · [字段定义](../../DATASET.md)*
