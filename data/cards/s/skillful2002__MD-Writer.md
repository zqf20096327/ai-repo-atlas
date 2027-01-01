# skillful2002/MD-Writer

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/skillful2002/MD-Writer) · 个人维护 · 中文 README

**本地优先的 Markdown 所见即所得编辑器，内置 AI 写作助手**

基于 Tauri 2 + Rust + TipTap 构建的跨平台桌面 Markdown 编辑器，采用 local-first 设计，文档与图片默认保存在本机。渲染态直接编辑代码块、表格、数学公式、Mermaid 图；提供保存前快照历史、跨文件全文检索、多窗口、标签页、图床上传（9 种预设，AES-256-GCM 加密凭据）与 PDF/HTML/Word/长图/公众号导出。AI 默认关闭，启用后支持流式对话、摘要/大纲/翻译/润色等命令，仅发送必要上下文到用户配置的端点。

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

- 渲染态编辑代码块/表格/LaTeX/Mermaid，无需源码-预览切换
- 保存前快照版本历史，可按数量与天数配置保留策略
- 9 种图床预设，凭据 AES-256-GCM 加密，本地地址默认封锁
- 内置 Ollama 与 OpenAI 兼容预设的多模型 AI 助手（默认关闭）

## 适用场景

- 写作技术文档时在渲染态直接编辑公式与图表
- 导出适配公众号排版的文章
- 启用本地 Ollama 在离线环境下使用 AI 辅助写作
- 依赖本地存储与版本快照管理重要 Markdown 文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L27: **MD Writer** is a cross-platform, AI-capable, local-first Markdown editor. It combines Tauri 2's native desktop bo
> L44: - **AI assistant (off by default)**: the bottom-right AI Dock supports streaming Markdown replies, stopping generat
> L47: - **Multi-model support**: built-in Ollama and OpenAI-compatible presets, provider add/remove, default provider and

## 星数曲线

```mermaid
xychart-beta
    title "skillful2002/MD-Writer 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 20 --> 29
    line [21, 24, 25, 26, 27, 28]
```

2026-12-23 21 → 2027-01-01 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e8860e9db56f` · [字段定义](../../DATASET.md)*
