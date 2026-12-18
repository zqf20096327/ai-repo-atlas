# firekern/zusia

⭐ 46 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/firekern/zusia) · 个人维护

**Zotero 内的论文研读助手面板：向所选 agent 提问正在读的论文**

以 Zotero 插件（.xpi）形式安装的侧边面板，读取当前打开的 PDF，将其分页并生成含公式、图表位置的阅读地图，使助手按需读取指定页并引用；回答支持 KaTeX 渲染的 LaTeX、定理编号框、可保存为 Zotero 笔记的绘图，以及图像提问。通过 Claude Code、Codex、Antigravity、ACP registry 中的 agent 或本地 Ollama/Unsloth 端点接入模型，使用用户自身登录，无中转服务器与 API key。每篇论文保留可编辑的阅读记忆（摘要、理解状态、/remember 笔记）。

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

- 分页与阅读地图机制：助手只打开所需页并引用印刷页码
- 回答内 KaTeX 数学、定理编号框与 \ref 链接（带返回跳转）
- 通过 ACP registry 一键添加 agent，或填写 Ollama/Unsloth 的 /v1 URL 接本地模型
- 无 Zusia 服务器与 API key，仅用户所选助手与其 provider 通信

## 适用场景

- 读论文时向 AI 提问当前 PDF 的内容、公式或图表
- 让 agent 检查论文中某个定理证明的步骤
- 把推导过程和示意图保存为 Zotero 笔记附在文献下

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  Your study buddy inside Zotero. Ask about the paper you're reading. Get maths, drawings and proofs back.
> L19: - 💬 A chat **next to the PDF** that reads the **whole paper**, in its own panel at the side of the window.
> L25: - 🔌 **Any brain on top**: your subscription through **Claude Code, Codex or Antigravity**, **any ACP agent** from t

## 星数曲线

```mermaid
xychart-beta
    title "firekern/zusia 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 30 --> 47
    line [31, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 46]
```

2026-11-19 31 → 2026-12-18 46（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1c7a4ce1787f` · [字段定义](../../DATASET.md)*
