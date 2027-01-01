# firekern/zusia

⭐ 55 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/firekern/zusia) · 个人维护

**Zotero 内的论文学习助手面板：向你已有的 AI 助手提问**

Zusia 是一个 Zotero 7–11 插件（.xpi 安装），在 PDF 旁提供聊天面板，读取整篇论文并回答问题。回答支持 KaTeX 渲染的 LaTeX、定理编号盒与可跳转的交叉引用链接，以及可保存为 Zotero 笔记的绘图；可读取当前页/截图/粘贴图片。它按页切分论文并生成阅读地图，仅发送所需页面；为每篇论文保存阅读记忆与 /remember 笔记。它本身是客户端，不设中间服务器，复用用户在 Claude Code、Codex、Antigravity、ACP agent 或本地模型（Ollama、Unsloth）中的登录，无需购买 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取整篇论文并按页与阅读地图按需引用，追问不重复发送全文
- LaTeX 定理盒与可跳转/返回的交叉引用链接，绘图可存为 Zotero 笔记
- 复用已有助手的订阅登录，无 Zusia 服务器、无 API key
- 支持 ACP registry 一键添加 agent 与本地模型（Ollama/Unsloth）

## 适用场景

- 读论文时直接向 Claude Code 等助手提问定理证明与推导
- 选中 PDF 段落让助手解释或按自定义问题追问
- 用本地模型在无 API key 的情况下辅助阅读论文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12:  Agent Client Protocol client
> L29:  How Zusia works: the paper open in Zotero goes to the Zusia panel, which asks the assistant you already use with y

## 星数曲线

```mermaid
xychart-beta
    title "firekern/zusia 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 40 --> 56
    line [41, 42, 43, 44, 45, 46, 47, 50, 53, 54, 55, 55]
```

2026-12-03 41 → 2027-01-01 55（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `89937c3b7603` · [字段定义](../../DATASET.md)*
