# skillful2002/MD-Writer

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/skillful2002/MD-Writer) · 个人维护 · 中文 README

**本地优先的跨平台 Markdown 所见即所得编辑器，含 AI 写作助手**

基于 Tauri 2 + Rust 领域核心 + TipTap 构建的桌面 Markdown 编辑器，支持 Windows/macOS/Linux。核心机制：代码块、表格、数学公式、Mermaid 等块在渲染态直接编辑；文档默认保存在本机，保存前自动生成快照用于回滚，支持跨文件全文搜索、多窗口与标签页。AI 功能默认关闭，需用户自行配置模型端点，输出以建议形式呈现、确认后才插入文档；仅发送必要的上下文到配置的端点。导出支持公众号格式、HTML、Word、长图与 PDF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 渲染态编辑代码块、表格、LaTeX 公式与 Mermaid 图，无需切换源码/预览
- 本地优先：文档与图片留在本机，保存前快照可回滚（默认保留 30 份/7 天）
- AI 助手默认关闭，输出需确认后插入，支持摘要/大纲/翻译/润色等写作命令
- 内置 Ollama 与 OpenAI 兼容预设，多 provider/多模型切换

## 适用场景

- 写技术文档时直接在渲染态编辑表格、公式与图表
- 本地写作并按公众号/HTML/Word/PDF 格式导出发布
- 配置本地 Ollama 在离线环境下使用 AI 摘要与润色

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L27: **MD Writer** is a cross-platform, AI-capable, local-first Markdown editor. It combines Tauri 2's native desktop bo
> L44: - **AI assistant (off by default)**: the bottom-right AI Dock supports streaming Markdown replies, stopping generat
> L47: - **Multi-model support**: built-in Ollama and OpenAI-compatible presets, provider add/remove, default provider and

## 星数曲线

```mermaid
xychart-beta
    title "skillful2002/MD-Writer 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 29
    line [21, 24, 25, 26, 27, 28, 28]
```

2026-12-23 21 → 2027-01-02 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `95aca4b481d8` · [字段定义](../../DATASET.md)*
