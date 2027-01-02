# woodti/noda

⭐ 161 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/woodti/noda) · [官网](https://woodui.com/noda/) · 组织维护 · 中文 README

**给 macOS 工程师的本地优先原生白板，AI Agent 可直接画图改图**

纯 Swift 编写的 macOS 原生无限画布应用，约 5 MB，无 Electron 与第三方依赖，以 JSON 文件保存在本地 Documents 目录。功能覆盖架构图、思维导图（三种自动布局）、可编辑表格、本地文件夹画廊与拼音搜索；支持 Excalidraw/Draw.io 双风格切换与 Mermaid 双向转换。AI 部分：内置 noda CLI 与 Agent Skill，供 Claude Code、Codex、Cursor、OpenCode 等编程助手调用建图与补丁改图，画布支持热重载；应用内另有可选 AI 工作室。系统要求 macOS 26+ 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 noda CLI 与 Agent Skill，Claude Code / Codex 等可对话式建图与补丁改图
- Excalidraw 手绘风与 Draw.io 架构风一键切换，7 套主题 5 种底纹
- 本地 JSON 开放格式，Mermaid 双向编辑、.excalidraw 读写、SVG/PNG 导出
- 毫秒级中文拼音全文搜索并同步 CoreSpotlight

## 适用场景

- 让 AI 编程助手读取仓库代码后在画板里生成系统架构图
- 画思维导图与数据表格并导出 PNG 放进 PR 或文档
- 在本地管理架构画板并用 Git/iCloud 备份协作

## 场景标签

 · 领域:效率/图形工具

## 证据(README 行号)

> L39: > **纯 Swift 零第三方依赖、零 Electron、本地优先、体积小巧的 macOS 原生无限白板与架构画图工具（MIT 永久免费开源）。**
> L40: > 融合 **Excalidraw 手绘质感** 与 **Draw.io 精准架构风**，自带多布局思维导图、可编辑表格、本地文件夹画廊与毫秒级拼音搜索；同时原生支持 **AI Agent**（内置 `noda` CLI 与 Ag
> L116: - **应用内 AI & Skills 工作室（`⇧⌘A`）**：支持 DeepSeek（手动填 Key 或读取 `~/.env`）、Apple Intelligence 端侧模型、任意 OpenAI 兼容接口及本地 Ollam

## 星数曲线

```mermaid
xychart-beta
    title "woodti/noda 星数(近 19 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 176
    line [4, 16, 57, 87, 93, 107, 126, 133, 141, 146, 148, 149, 150, 154, 155, 156, 160, 161, 161]
```

2026-12-09 4 → 2027-01-02 161（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `84c94b09d26b` · [字段定义](../../DATASET.md)*
