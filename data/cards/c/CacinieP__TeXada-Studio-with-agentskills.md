# CacinieP/TeXada-Studio-with-agentskills

⭐ 61 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/CacinieP/TeXada-Studio-with-agentskills) · [官网](https://github.com/CacinieP/TeXada-Studio-with-agentskills/blob/main/docs/local-studio.md) · 个人维护 · 中文 README

**本地 LaTeX 工作台：编辑、离线编译与图片识别修复审阅**

运行在本机的 LaTeX 写作工作台，整合 Monaco 源码编辑、Tectonic 离线中文 PDF 编译预览、公式/表格语法检查与修复、图片/PDF 识别导入（OCR 转 LaTeX）。修复遵循「检查→生成对比候选→人工采用」流程，确定性规则先行，模型建议经防篡改守卫与编译测试。AI 功能需在软件内一键下载本地模型（MiniCPM-V）或连接本机 Ollama/llama.cpp，默认不捆绑模型，不装模型也可写作、检查与编译。AGPL-3.0-only 许可，维护者为个人。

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

- macOS/Windows 自包含桌面安装包，内置 Tectonic 编译器与 30 余个宏包、中文字体
- 图片/PDF 识别导入为可编辑 LaTeX，附原图对照审阅窗
- 修复候选左右对比审阅，配防篡改守卫、编译测试与一键撤销
- 仅允许 127.0.0.1/localhost 的本地模型连接

## 适用场景

- 离线写中文 LaTeX 讲义、试卷、论文并即时编译预览
- 把讲义照片或扫描 PDF 分页识别为 LaTeX 草稿并逐页校订
- 用规则与本地模型检查修复残缺公式和表格合计错误
- 导出含检查与修改记录的 .audit.md 质检报告

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: **TeXada Studio** 是一款完全运行在你自己电脑上的 **本地 LaTeX 写作、图片/PDF 识别导入与智能审阅工作台**。
> L7: 它将 LaTeX 源码编辑、离线中文 PDF 编译预览、公式与表格语法检查、左右对比审阅修复整合在同一个窗口中。默认在本机识别、修复和编译，可离线使用。在 Agent 面板可为单次任务启用 ModelBest API 云端辅助。

## 星数曲线

```mermaid
xychart-beta
    title "CacinieP/TeXada-Studio-with-agentskills 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-09"]
    y-axis "stars" 1 --> 66
    line [6, 13, 17, 23, 28, 32, 36, 41, 45, 47, 49, 52, 54, 61, 61]
```

2026-11-10 6 → 2026-12-09 61（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `74f121ef1625` · [字段定义](../../DATASET.md)*
