# woodti/noda

⭐ 146 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/woodti/noda) · [官网](https://woodui.com/noda/) · 组织维护 · 中文 README

**让 Claude Code/Codex 生成并可本地精修的 macOS 原生白板绘图应用**

纯 Swift 编写的本地优先 macOS 白板/图表应用，无需 Electron，附 noda CLI 与 Agent Skill。AI 编码代理（Claude Code、Codex、Cursor、OpenCode）扫描代码库后生成或热更新 .noda 架构图，用户可拖拽布局、切换手绘/工程蓝图双风格、撤销代理编辑。支持架构图、思维导图、结构化表格、Markdown/Mermaid/.excalidraw 双向转换与 2× PNG/SVG 导出。文件存于本地 JSON，无云锁定。限制：仅 macOS 26+ Apple Silicon，暂无实时多人协作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- noda CLI 支持 create/patch/mermaid 命令，画布热重载并记录 ⌘Z 撤销快照
- Excalidraw 手绘风与 Draw.io 工程蓝图风一键切换，含 7 主题 5 网格背景
- 本地 JSON 文件 + Finder/Git/iCloud 兼容，全文搜索支持中文拼音首字母
- 内置 AI Studio 支持 DeepSeek、Apple Intelligence、OpenAI 兼容端点与本地 Ollama

## 适用场景

- 让编码代理扫描仓库后自动绘制服务架构图
- 在 PR 中导出 2× PNG 架构图到 docs 目录
- 把 RFC 文档转成思维导图与对比表格
- 本地维护可 Git 版本化的图表工作簿

## 场景标签

 · 领域:开发工具/图表绘制

## 证据(README 行号)

> L38: > **Noda** is a local-first, **pure Swift macOS whiteboard and diagramming app** (zero Electron, zero third-party d
> L114: - **Built-In AI & Skills Studio (`⇧⌘A`)**: Generate diagrams, mind maps, tables, or surgical patches inside the ap
> L163: - **Do I need an API key to use Noda or the `noda` CLI with Claude Code / Codex?**

## 星数曲线

```mermaid
xychart-beta
    title "woodti/noda 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 154
    line [4, 16, 57, 87, 93, 107, 126, 133, 141]
```

2026-12-09 4 → 2026-12-18 141（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b92e6513d544` · [字段定义](../../DATASET.md)*
