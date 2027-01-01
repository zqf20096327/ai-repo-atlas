# tylina/tylina

⭐ 16 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/tylina/tylina) · [官网](https://tylina.github.io/) · 个人维护 · 中文 README

**网页与桌面端 Typst 可视化文档编辑器，内置 AI 助手**

开源的 document-first Typst 编辑器，可在浏览器（WASM Workers 编译）和桌面（macOS/Windows/Linux，本地 Typst/Tinymist 进程）运行。用户直接在排版页面上书写，也可切换源码编辑。支持简历、海报、学术演示、图表、论文、笔记本、报告、书籍等文档类型，提供模板库、Slides 演示模式、公式与图表可视化工具、PDF/工作区导出。内置 Pi Agent，可在设置中配置模型 API 端点与密钥，无需安装 CLI；桌面版另支持外部 ACP agents。项目保持普通 Typst 源文件，支持本地工作区、版本历史与 GitHub/GitLab 导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Web 版在浏览器内用 WASM Workers 编译，无需服务器或本地安装
- Web 与桌面均内置 Pi Agent，配置模型 API 端点与 key 即可使用
- AI 为可选项，文档功能不依赖 AI；项目保持普通 Typst 源与资源
- 提供嵌入 SDK 与 MCP App、Coding Agent Skill 等多种集成形态

## 适用场景

- 在浏览器里直接写简历、海报、论文等 Typst 排版文档
- 制作学术演示幻灯片并导出 PDF
- 在写作时让 AI 助手协助起草和编辑文档
- 把 Typst 编辑器嵌入自己的 Web 平台

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Tylina is an open-source, document-first editor for Typst, available in your browser and on your desktop.
> L18: - **Work with your agent.** Keep conversations and document tools beside your writing. Both Web and desktop include
> L36: AI is optional and uses your configured provider and API key; model requests go to that provider.

## 星数曲线

```mermaid
xychart-beta
    title "tylina/tylina 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 17
    line [12, 13, 14, 15, 16, 16]
```

2026-12-21 12 → 2027-01-01 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `61a23d9fc4c2` · [字段定义](../../DATASET.md)*
