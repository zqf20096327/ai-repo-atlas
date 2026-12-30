# tony-antonelli/officellm

⭐ 17 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/tony-antonelli/officellm) · [官网](https://officellm.vn) · 组织维护

**用已装的 AI agent CLI 编写 LaTeX/HTML 文档的桌面应用**

OfficeLLM 是一个桌面应用，把聊天、LaTeX/HTML 源码与实时编译的 PDF 放在同一窗口：用户运行本机已安装的 agent CLI（Claude Code、Codex CLI、GitHub Copilot CLI、Gemini CLI），由 agent 修改源文件，保存后用内置 Tectonic 重新编译。支持在 PDF 上圈选区域或选中文本来指定修改位置、附加文件夹作为知识源、每次编辑保存前后版本历史、从提示生成 HTML 幻灯片、从 .docx 转 LaTeX。提供 Windows Microsoft Store 与官网安装包，也可从源码构建（需 Node.js 22、Rust、Tauri 2）。可选的同步/共享/Market 功能依赖 Cloudflare Workers 后端，其余功能可离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用本机已登录的 agent CLI（Claude Code/Codex/Copilot/Gemini CLI），使用用户自己的订阅
- PDF 圈选区域或选中文本并带页码/源行上下文发送给 agent
- Tectonic 内置于安装器，文件变更即重新编译实时预览
- 附加文件/文件夹/其他项目作为知识源，变更在下一轮告知 agent

## 适用场景

- 用对话式 agent 长期撰写毕业论文、项目报告等格式严格的 LaTeX 长文档
- 从文档或提示生成答辩/演讲幻灯片并在同一应用内编辑演示
- 把已有 .docx 文档转入自己的 LaTeX 模板并标记需检查处
- 师生或小团队通过同步、评论与审计日志协作写一份报告

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: OfficeLLM is a desktop app for writing theses, reports, papers and slide decks with the AI agent already
> L52: - **The agent you already have.** OfficeLLM runs Claude Code, Codex CLI, GitHub Copilot CLI or Gemini CLI from your

## 星数曲线

```mermaid
xychart-beta
    title "tony-antonelli/officellm 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-30"]
    y-axis "stars" 5 --> 18
    line [6, 12, 13, 14, 16, 17, 17]
```

2026-12-07 6 → 2026-12-30 17（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cd1a8b9c7266` · [字段定义](../../DATASET.md)*
