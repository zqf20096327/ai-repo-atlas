# woodti/noda

⭐ 141 · Swift · MIT · 推送 2026-12-17 · [GitHub](https://github.com/woodti/noda) · [官网](https://woodui.com/noda/) · 个人维护 · 中文 README

**让 Claude Code/Codex 画架构图并在 macOS 原生白板中精修**

纯 Swift 编写的 macOS 白板应用（约 3.5 MB，无 Electron），提供 `noda` CLI 与 Agent Skill，供 Claude Code、Codex 等编码 agent 创建、检查、增量修补和导出图表；用户随后在画布上拖拽、改线、调样式，agent 修改支持热重载与单步撤销。支持手绘/建筑双视觉引擎、7 主题、多页工作簿、思维导图、结构化表格、Mermaid 与 .excalidraw 双向转换。画布功能 100% 离线可用，AI Studio 为可选项。要求 macOS 26+ 与 Apple Silicon。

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

- `noda` CLI 支持 create/patch/mermaid 命令，agent 编辑画布热重载并可 ⌘Z 撤销
- 手绘（Excalidraw 风格）与建筑（Draw.io 风格）双引擎一键切换，7 主题 5 网格背景
- 本地 JSON 文件存储（~/Documents/Noda/），支持全文搜索、拼音检索与 Spotlight 索引
- AI Studio 可接 DeepSeek、Apple Intelligence、OpenAI 兼容端点或本地 Ollama

## 适用场景

- 让编码 agent 扫描仓库并生成服务架构图
- 把 RFC 文档转成思维导图与对比表格
- 为 PR 导出高分辨率架构图 PNG
- 离线管理与 Git 版本化本地图表文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L50: > Noda gives **Claude Code**, **Codex**, and other coding agents a native CLI (`noda`) and Agent Skill to create, i
> L174: All canvas, CLI, mind map, table, gallery, and export features work 100% offline with no API key. If you also want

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dc9c89d6c897` · [字段定义](../../DATASET.md)*
