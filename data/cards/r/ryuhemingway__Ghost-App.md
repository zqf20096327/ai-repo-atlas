# ryuhemingway/Ghost-App

⭐ 20 · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/ryuhemingway/Ghost-App) · [官网](https://integratedagentics.com/ghost) · 个人维护

**macOS 刘海常驻 AI 工作台：聊天、文件、代理会话合一**

以菜单栏/摄像头刘海弹出的 macOS 原生工作面，⌥Space 唤起，将聊天、文件生成、本地文档检索、记忆库、定时器、日历提醒与编码代理会话合并到单一入口。内置意图分类器将请求路由到 8 个 provider（LM Studio/Ollama 本地，Claude/Gemini/DeepSeek 等云端），本地模型经工具调用能力探测后获得工具执行框架；文档索引用 SQLite+FTS5 全文检索，支持 30+ 格式；80 个工具按四级风险分级，配撤销日志。免费试用一天后需一次性买断，需 macOS 14+。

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

- 8 个 provider 路由：LM Studio/Ollama 全本地 + Claude/Gemini/DeepSeek/OpenAI 兼容服务
- SQLite+FTS5 本地文档索引，30+ 格式，无云端嵌入 API
- Agents 标签集中管理 Claude Code/Codex/opencode 会话与子代理，含授权确认卡片
- 本地生成 DOCX/PDF/PPTX/XLSX 等真实文件并验证写入

## 适用场景

- 在不切换窗口的情况下向本地或云端模型提问并附文件
- 集中查看和批准本机各编码代理的会话与权限请求
- 对本地文件夹做全文检索并按出处打开文件

## 场景标签

`AI 助手` `编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L15: Every AI tool today has the same problem: you're the one doing all the context switching. ChatGPT tab, local model 
> L51: Ghost routes every prompt through an intent classifier that detects what you're actually trying to do — Answer, Res
> L85: Ghost indexes folders you approve into a local SQLite database with FTS5 full-text search — 3,500-character chunks 

## 星数曲线

```mermaid
xychart-beta
    title "ryuhemingway/Ghost-App 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-30"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-01 19 → 2026-12-30 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `92f515d51e63` · [字段定义](../../DATASET.md)*
