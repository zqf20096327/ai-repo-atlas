# charmbracelet/crush

⭐ 29,708 · Go · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/charmbracelet/crush) · [官网](https://crush.charm.land) · 组织维护

**终端里的 agentic 编程工具，接入用户自选 LLM**

Crush 是运行在终端中的 agentic 编码工具，将用户的工具、代码与工作流接入所选 LLM。关键机制：通过 OpenAI 或 Anthropic 兼容 API 接入多模型并可在会话中切换且保留上下文；按项目维护多会话与上下文；利用 LSP 获取代码上下文；通过 MCP（http/stdio/sse）扩展能力，支持 Claude Channels 推送实时事件；提供内置配置自身技能；支持 client/server 模式与 HTTP API；覆盖 macOS、Linux、Windows、Android、FreeBSD 等平台。许可证为 FSL-1.1-MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,156 位贡献者
- 涨星:近 1 天 **+14**(自 20261016 起算)
- 安装:npm 包 `@charmland/crush` 月下载 38,520
- 平台:WINDOWS / MACOS / LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 多模型接入（OpenAI/Anthropic 兼容 API），会话中切换并保留上下文
- 利用 LSP 提供代码上下文，多会话按项目维护
- 通过 MCP（http/stdio/sse）扩展，支持事件实时推入会话
- client/server 模式与 HTTP API，覆盖多平台终端

## 适用场景

- 在终端里用自选 LLM 进行 agentic 编码
- 在多个项目/会话间切换并保留各自上下文
- 通过 MCP 接入自有工具并对 CI 失败、webhook 等事件自动响应

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Your new coding bestie, now available in your favourite terminal. Your tools, your code, and your workflows, wired 
> L19: - **Extensible:** add capabilities via MCPs (`http`, `stdio`, and `sse`)
> L59: You can also use Crush with Anthropic, OpenAI, Gemini, OpenRouter, Bedrock,

## 星数曲线

```mermaid
xychart-beta
    title "charmbracelet/crush 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 29040 --> 29768
    line [29100, 29114, 29125, 29138, 29153, 29157, 29165, 29176, 29199, 29213, 29218, 29219, 29228, 29246, 29266, 29267, 29275, 29276, 29287, 29296, 29323, 29346, 29545, 29636, 29670, 29708]
```

2026-11-17 29,100 → 2026-12-16 29,708（+608）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e43077e02511` · [字段定义](../../DATASET.md)*
