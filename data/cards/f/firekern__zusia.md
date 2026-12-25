# firekern/zusia

⭐ 53 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/firekern/zusia) · 个人维护

**Zotero 内的论文研读助手面板，接入已有 CLI agent 或本地模型**

以 Zotero 7-11 插件（.xpi）形式提供的论文问答面板：读取当前打开的 PDF（分页、带印刷页码与公式/图表阅读地图），将论文内容交给用户已登录的助手处理。支持 LaTeX 数学渲染（KaTeX）、定理/引理编号框与可点击跳转的交叉引用、回答内绘图并可存为 Zotero 笔记、图片提问、逐论文阅读记忆（/remember、/forget）。通过 Claude Code、Codex、Antigravity、任意 ACP agent 或本地 Ollama/Unsloth 端点使用，无 Zusia 服务器、无 Zusia 账号、无需 API key。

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

- 分页阅读地图按需打开页面并引用页码，追问不重发全文
- KaTeX 数学渲染、定理编号框与可跳转的 \ref 链接
- 回答内绘图，可保存为 PNG/SVG 或 Zotero 笔记
- 接入 ACP registry 一键添加 agent，或本地 Ollama/Unsloth /v1 端点

## 适用场景

- 读论文时在侧栏直接提问公式推导与证明正确性
- 选中 PDF 段落让助手解释并保留澄清记录
- 把当前页图表发给助手进行图像问答
- 断网或本地环境下通过 Ollama 使用本地模型答疑

## 场景标签

`AI 助手` `科研工具` · 领域:对话与助手

## 证据(README 行号)

> L5:  Your study buddy inside Zotero. Ask about the paper you're reading. Get maths, drawings and proofs back.
> L19: - 💬 A chat **next to the PDF** that reads the **whole paper**, in its own panel at the side of the window.
> L29:  How Zusia works: the paper open in Zotero goes to the Zusia panel, which asks the assistant you already use with y

## 星数曲线

```mermaid
xychart-beta
    title "firekern/zusia 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 37 --> 54
    line [38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 50, 53, 53]
```

2026-11-26 38 → 2026-12-25 53（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `55691c4b0fbc` · [字段定义](../../DATASET.md)*
