# myths-labs/prometheus-avatar

⭐ 19 · HTML · MIT · 推送 2026-11-21 · [GitHub](https://github.com/myths-labs/prometheus-avatar) · [官网](https://prometheus.mythslabs.ai) · 个人维护 · 中文 README

**开发者的虚拟化身 SDK：用 LLM 输出驱动带表情与口型的 2D 化身**

开源 TypeScript SDK（@prometheusavatar/core），在网页画布上渲染 .model3.json 2D 模型文件，将 LLM 输出转化为带唇形同步、情绪表情与动作的说话化身。TTS 默认用浏览器内置语音合成，也可实现 ITTSEngine 接入自有引擎；LLM 侧定义 ILLMProvider 接口，SDK 本身不带模型文件与 LLM 服务商。另提供 MCP 服务器（17 个工具）与 Agent Skill，使 Claude Desktop、Cursor 等 MCP 客户端获得化身。附数字资产市场，创作者获 80-90% 销售分成。模型文件需自备并自行确认许可。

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

- npm 包 @prometheusavatar/core，5 行代码初始化化身
- 文本情绪检测驱动表情与动作，唇形由文本估算或音频振幅驱动
- MCP 服务器暴露 17 个工具供任意 MCP 客户端接入
- 数字资产市场支持创作者与 AI 代理出售皮肤/声音/动作等资产

## 适用场景

- 给自己的 AI 应用加一个会说话、有表情的网页化身
- 让 Claude Desktop 或 Cursor 这类 MCP 客户端拥有可视化形象
- 让编程 agent 在执行任务时通过化身展示思考/执行/完成状态
- 作为创作者在市场上出售化身皮肤、声音与动作包

## 场景标签

 · 领域:AI 应用开发/虚拟化身

## 证据(README 行号)

> L42: |🔌 **Pluggable LLMs**|The SDK defines the `ILLMProvider` interface; `examples/multi-llm/` wires several OpenAI-comp
> L44: |🧩 **MCP Server**|`npx @prometheusavatar/mcp-server` — any MCP client (Claude, GPT, Gemini) gets an avatar|
> L45: |📦 **SDK**|Drop-in `@prometheusavatar/core` for your own apps|

## 星数曲线

```mermaid
xychart-beta
    title "myths-labs/prometheus-avatar 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4e6646d83f91` · [字段定义](../../DATASET.md)*
