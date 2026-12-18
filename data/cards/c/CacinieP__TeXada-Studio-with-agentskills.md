# CacinieP/TeXada-Studio-with-agentskills

⭐ 56 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/CacinieP/TeXada-Studio-with-agentskills) · [官网](https://github.com/CacinieP/TeXada-Studio-with-agentskills/blob/main/docs/local-studio.md) · 个人维护 · 中文 README

**本地 LaTeX 工作台：识别导入、语法检查修复与离线 PDF 编译**

完全在本机运行的 LaTeX 写作与文档处理工作台，整合 Monaco 源码编辑、Tectonic 离线中文 PDF 编译预览、公式/表格语法检查与左右对比审阅修复。修复流程遵循先检查、生成候选、人工采用的规则路径；可选本地视觉模型（MiniCPM-V 或本机 Ollama/llama.cpp）实现图片/扫描 PDF 的 OCR 转 LaTeX 及残缺公式的修复候选，并通过防篡改守卫拦截改写数字或删减正文的建议。macOS/Windows 提供自包含安装包，内置 30 余个宏包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片/扫描 PDF 识别为 LaTeX 草稿，带原图对照审阅窗
- 确定性规则修复加本地模型候选建议，人工对比后才采用
- 桌面版内置 Tectonic 与 30 余个宏包，无需安装 TeX Live
- 仅允许 127.0.0.1 本机模型连接，文档数据全部保存在本地

## 适用场景

- 把讲义照片或扫描 PDF 转成可编辑的 LaTeX
- 离线写中文论文并实时编译预览 PDF
- 检查并修复残缺公式与表格合计，不静默改稿

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **TeXada Studio** 是一款完全运行在你自己电脑上的 **本地 LaTeX 写作、图片/PDF 识别导入与智能审阅工作台**。
> L7: 它将 LaTeX 源码编辑、离线中文 PDF 编译预览、公式与表格语法检查、左右对比审阅修复整合在同一个窗口中。默认在本机识别、修复和编译，可离线使用。在 Agent 面板可为单次任务启用 ModelBest API 云端辅助。
> L103:  - 对剩余问题再请求本地模型，并通过**防篡改守卫**严格拦截任何试图偷改数字、变量、正负号或删减正文项的建议，同时自动测试候选稿能否顺利编译。

## 星数曲线

```mermaid
xychart-beta
    title "CacinieP/TeXada-Studio-with-agentskills 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-16", "2026-12-18"]
    y-axis "stars" 44 --> 62
    line [45, 47, 49, 52, 54, 61, 56, 56]
```

2026-11-19 45 → 2026-12-18 56（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `42178b5243cd` · [字段定义](../../DATASET.md)*
