# hyperfield/ai-file-sorter

⭐ 1,992 · C++ · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/hyperfield/ai-file-sorter) · [官网](https://filesorter.app) · 个人维护

**跨平台桌面应用：用本地或远程 LLM 整理文件并生成重命名建议**

AI File Sorter 是一款 Windows/macOS/Linux 桌面应用，用本地或远程 LLM 对图片、文档与受支持的音视频文件做分类归档和重命名建议：图片用内置视觉模型读取内容生成描述性文件名，文档基于文本内容总结并命名，音视频读取内嵌元数据标签生成文件名。所有建议先经预览表审查、可编辑后才执行移动/重命名，支持 dry-run、撤销与本地学习缓存。可注册自定义 GGUF 模型实现完全离线运行，也可配置 Gemini、OpenAI 或 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地视觉/文本 LLM 分析图片与文档内容生成分类与文件名建议
- 自定义 GGUF 模型注册（配 MMProj 支持图片分析），可完全离线运行
- dry-run 预览、审查表排序、持久化 Undo 与已批准决策的本地学习
- 分类白名单、两种分类模式与多语言界面（含简体中文）

## 适用场景

- 整理 Downloads、外置硬盘或 NAS 里的杂乱文件
- 给大量照片、截图批量生成有意义的文件名
- 按既有目录结构归档并保持分类一致性
- 隐私敏感场景下完全本地离线分析文件

## 场景标签

 · 领域:文件管理/桌面工具

## 证据(README 行号)

> L20: AI File Sorter is a cross-platform desktop application that uses AI to organize files and suggest cleaner, more con
> L104: - **AI-powered categorization**: Sort files using either local AI models on your computer or remote models with yo
> L114: - **Grouped model selection**: The **Select LLM** dialog has a **Local LLMs** tab for built-in models and custom G

## 星数曲线

```mermaid
xychart-beta
    title "hyperfield/ai-file-sorter 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1904 --> 2000
    line [1912, 1915, 1927, 1928, 1932, 1933, 1936, 1938, 1944, 1947, 1950, 1952, 1954, 1956, 1961, 1966, 1969, 1971, 1973, 1977, 1979, 1981, 1984, 1985, 1989, 1992, 1992]
```

2026-11-24 1,912 → 2026-12-23 1,992（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `46d76b7668eb` · [字段定义](../../DATASET.md)*
