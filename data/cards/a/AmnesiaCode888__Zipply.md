# AmnesiaCode888/Zipply

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AmnesiaCode888/Zipply) · [官网](https://zipply.my/) · 个人维护

**无审查编码 Agent 桌面应用，接入 Zipply 云/兼容 API**

基于 Electron 的桌面 AI 编码 Agent，覆盖 Windows 与 Linux，可读取、搜索、编辑项目文件并运行命令和测试，展示 diff。接入 Zipply Cloud 的无审查模型，同时支持 OpenRouter、Anthropic 协议及 OpenAI 兼容端点作为自定义 provider；支持 MCP 服务器管理、Telegram 远程控制、本地离线语音输入、BM25+向量代码索引、PDF 等 viewer 与 checkpoint。提供 API key 供自有应用调用。桌面版提供预编译安装包，macOS 需自行签名构建；源码以 BSL 1.1 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 可读取/搜索/编辑文件、运行命令与测试并展示 diff
- 支持 MCP 服务器管理与插件信任策略
- OpenRouter、Anthropic 协议与 OpenAI 兼容端点多通道接入
- 混合 BM25 + 向量/AST 代码索引与项目记忆检索

## 适用场景

- 在本地项目中让 AI 直接改代码并跑测试
- 通过 Telegram 远程控制聊天与项目
- 搭建 OCR/代码检索等自定义 AI 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Use uncensored models through **Zipply Cloud**. The desktop agent edits project files, runs tests and shows the diff
> L65: - **Chats and models.** Zipply connects to Zipply Cloud, OpenRouter, Anthropic, or OpenAI-compatible servers. Setti
> L66: - **Project work.** The agent reads, searches and edits files, runs commands, asks questions and follows the select

## 星数曲线

```mermaid
xychart-beta
    title "AmnesiaCode888/Zipply 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-25", "2027-01-02"]
    y-axis "stars" 20 --> 27
    line [21, 22, 24, 25, 26, 26]
```

2026-12-04 21 → 2027-01-02 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dba37f5a1ba1` · [字段定义](../../DATASET.md)*
