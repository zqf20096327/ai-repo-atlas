# tony-antonelli/officellm

⭐ 17 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/tony-antonelli/officellm) · [官网](https://officellm.vn) · 个人维护

**调用本机 AI agent CLI 撰写 LaTeX/HTML 文档的桌面应用**

基于 Tauri（Rust + React）的桌面应用，把聊天窗口、文档源码与实时编译 PDF 放在同一界面：用户对话，agent（Claude Code、Codex CLI、Copilot CLI、Gemini CLI）编辑 LaTeX/HTML 源文件，保存后用内置 Tectonic 重编译。支持在 PDF 上划选区域发起修改、附加文件夹/其他项目作为知识源、版本历史回滚、HTML 幻灯片与 MP4 导出、.docx 转 LaTeX，以及可选的同步/评论/审计日志（需登录，后端为 Cloudflare Workers）。macOS/Windows 提供安装包，Linux 需源码构建；文档文本会经所选 agent 发送到其提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行本机已装的 Claude Code/Codex/Copilot/Gemini CLI，展示每个文件读写操作
- PDF 划选区域或文本（⌘L）发起修改，Tectonic 保存即重编译
- 每轮 agent 修改前后保存版本快照，可查看差异或恢复
- Skills/Plugins/Templates 扩展机制与内置 Market 安装

## 适用场景

- 用已有的 agent CLI 订阅撰写毕业论文、研究报告等长文档
- 导师与学生或团队协作编写并评论同一文档
- 从提示生成答辩幻灯片并导出为单文件 HTML 演示
- 将现有 Word 文档转换为符合模板的 LaTeX 项目

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: OfficeLLM is a desktop app for writing theses, reports, papers and slide decks with the AI agent already
> L49: - **The agent you already have.** OfficeLLM runs Claude Code, Codex CLI, GitHub Copilot CLI or Gemini CLI from your
> L151: Each document type plugs in as a `DocumentCompiler` (Tectonic for LaTeX, a bundler for HTML slides) and each agent

## 星数曲线

```mermaid
xychart-beta
    title "tony-antonelli/officellm 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 5 --> 18
    line [6, 12, 13, 14, 16, 17, 17]
```

2026-12-07 6 → 2026-12-25 17（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `aff31a913fe0` · [字段定义](../../DATASET.md)*
