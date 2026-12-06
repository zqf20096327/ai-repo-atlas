# firekern/zusia

⭐ 43 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/firekern/zusia) · 个人维护

**Zotero 内的论文问答面板：向已有 AI 助手提问正在读的论文**

一个 Zotero 7–10 插件（.xpi 安装），在 PDF 侧边提供聊天面板：读取整篇论文并按页拆分、生成公式/图表的阅读地图，助手按需打开所需页码并引用；回答支持 KaTeX 渲染的定理编号框与可保存为 Zotero 笔记的绘图。模型来源复用用户已有的 Claude Code、Codex、Antigravity、ACP agent 登录，或通过 /v1 URL 接入 Ollama/Unsloth 本地服务；无 Zusia 服务器与账号，不要求 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整篇论文分页读取与公式/图表阅读地图，追问不重复发送全文
- LaTeX 定理编号框与 \ref 跳转链接（Back 返回）
- 绘图与推导同答案返回，可存为 PNG/SVG/Zotero 笔记
- 支持 ACP registry 一键添加 agent 及 Ollama/Unsloth 本地 /v1 端点

## 适用场景

- 读论文时对当前页、选中文段或图表直接提问
- 让 AI 检查论文中定理证明的步骤是否成立
- 把推导和示意图保存到 Zotero 笔记中供后续复习

## 场景标签

`文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5:  Your study buddy inside Zotero. Ask about the paper you're reading. Get maths, drawings and proofs back.
> L29:  How Zusia works: the paper open in Zotero goes to the Zusia panel, which asks the assistant you already use with y
> L153: CLI assistants remain the default and need no API key. Optionally, start Ollama or Unsloth, open **Settings → Zusi

## 星数曲线

```mermaid
xychart-beta
    title "firekern/zusia 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 13 --> 45
    line [15, 20, 21, 26, 30, 31, 35, 36, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-11-06 15 → 2026-12-06 43（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `9234f909f864` · [字段定义](../../DATASET.md)*
