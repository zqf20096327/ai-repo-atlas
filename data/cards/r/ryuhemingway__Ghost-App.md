# ryuhemingway/Ghost-App

⭐ 19 · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/ryuhemingway/Ghost-App) · [官网](https://integratedagentics.com/ghost) · 个人维护

**macOS 刘海区 AI 工作台：整合本地/云端模型与编码 agent**

以菜单栏/摄像头刘海形态呼出（⌥Space）的 macOS 桌面应用，将问答、文件创建、本地文档检索、记忆、定时器、日历/提醒、屏幕 OCR 与编码 agent 会话集中在一个界面。内置意图分类器将输入路由到八个 provider（LM Studio、Ollama 本地模型，及 Claude、Gemini、DeepSeek 等）或用户自己的 Claude Code/Codex 订阅。80 个工具按四级风险分类，所有动作默认关闭、逐项授权，附操作日志与撤销。macOS 14+，免费试用一天后一次性买断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个 provider 路由：LM Studio/Ollama 全本地，云端可选 Claude/Gemini/DeepSeek/OpenAI 兼容服务器
- 本地 SQLite+FTS5 文档索引，30+ 格式，无云端嵌入 API
- 80 个工具、四级风险分级、操作日志与一键撤销
- Agents 标签页汇总本机 Claude Code、Codex、opencode、DeepSeek Harness 会话

## 适用场景

- 用一个呼出界面替代多个 AI 标签页和本地模型 UI
- 在本地模型上跑带工具调用的完整 agent 流程
- 对本机文档做本地全文检索问答
- 在刘海处监控并批准编码 agent 的 shell/文件操作

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L17: So you type a question, attach a file, dictate a note, or start a focus timer — and Ghost routes it to the right mo
> L47: Ghost routes every prompt through an intent classifier that detects what you're actually trying to do — Answer, Res

## 星数曲线

```mermaid
xychart-beta
    title "ryuhemingway/Ghost-App 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dd85080cbffd` · [字段定义](../../DATASET.md)*
