# Be-a-Stone/steplens

⭐ 5 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Be-a-Stone/steplens) · [官网](https://lyq.homes/) · 个人维护 · 中文 README

**录制真实操作自动生成分步图文教程的本地优先工具**

StepLens 在用户正常操作软件时记录点击、快捷键与滚动，依据系统无障碍/UI Automation 控件外框在截图上圈出被操作控件并生成说明，形成可编辑、可导出 HTML/Markdown/Word/PDF 的分步文档。核心以 Rust 编写，桌面端为 Tauri 2 + React，文档以本地文件夹形式存储。AI 文案与 AI 自动生成为可选项：兼容 OpenAI 接口（默认 DeepSeek），失败时回退规则文案；AI 自动生成目前仅 Windows 预览。内置多平台发布插件与浏览器录制扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动记录点击、快捷键、滚动并在截图上圈选控件（基于无障碍/UI Automation）
- 默认纯本地运行，文档为本地文件夹（document.json + shots/）
- 导出 HTML、Markdown、Word（.docx）与 PDF，内置 CSDN/公众号/知乎/掘金等发布插件
- 提供 MCP 服务、Agent Skill 与 Chrome/Edge 录制扩展

## 适用场景

- 把自己反复操作的软件流程录成可分发的图文教程
- 给团队写操作手册并导出 PDF/Word
- 把生成的 Markdown 教程一键打包发布到知乎、CSDN 等平台
- 让 AI 按描述的教程需求在 Windows 上自动执行操作并成文

## 场景标签

`AI 写作` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: StepLens 在你正常操作软件时自动记录点击、快捷键与滚动，在截图上圈出被操作的控件并生成说明，最终形成可直接分发的分步图文文档。核心使用 **Rust**，桌面端基于 **Tauri 2 + React**；默认纯本地运行，
> L27: - **本地优先**：文档是本地文件夹（`document.json` + `shots/`），可整目录迁移；AI 文案可关闭，调用失败时回退规则文案。
> L30: - **可选 AI**：兼容 OpenAI 接口（默认 DeepSeek），支持录制后自动生成或编辑器内「AI 优化文案」；安装版 Windows 预览支持 AI 自动生成。

## 星数曲线

```mermaid
xychart-beta
    title "Be-a-Stone/steplens 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ebce8e35b874` · [字段定义](../../DATASET.md)*
