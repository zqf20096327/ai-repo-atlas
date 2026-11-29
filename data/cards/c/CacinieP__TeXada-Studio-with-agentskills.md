# CacinieP/TeXada-Studio-with-agentskills

⭐ 61 · Python · AGPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/CacinieP/TeXada-Studio-with-agentskills) · [官网](https://github.com/CacinieP/TeXada-Studio-with-agentskills/blob/main/docs/local-studio.md) · 个人维护 · 中文 README

**给 LaTeX 写作者的本地离线编辑、OCR 导入与审阅修复工作台**

完全本地运行的 LaTeX 工作台：Monaco 编辑器、5 套模板、82 条代码片段、Tectonic 离线中文 PDF 编译预览、报错定位与导出。规则层可检查并确定性修补括号、表格合计、零宽字符；配置本地视觉模型（MiniCPM-V 内置下载或连接本机 Ollama/llama.cpp）后可识图转 LaTeX 并生成经防篡改守卫与编译测试的修复候选，采用前需人工确认。桌面版自带编译器与运行引擎，无需预装 TeX Live 或 Python。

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

- 源码/PDF 双栏与报错行号点击定位的离线编译预览
- 图片/扫描 PDF 识别为 LaTeX 草稿，多页分批识别与人工审阅
- 先检查→候选对比→人工确认的修复流程，含防篡改守卫与候选编译测试
- 仅允许 127.0.0.1 本机模型连接，不上传云端

## 适用场景

- 把讲义照片、公式截图或扫描 PDF 转成可编辑的 LaTeX
- 离线编写并预览中文 LaTeX 文档与 Beamer 幻灯片
- 对残缺公式和表格合计错误生成候选修复并逐行对比审阅

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **TeXada Studio** 是一款完全运行在你自己电脑上的 **本地 LaTeX 写作、图片/PDF 识别导入与智能审阅工作台**。
> L42: 安装包默认不捆绑体积较大的 AI 模型文件，**装好软件立刻就能写稿、检查和编译 PDF**；需要识图或复杂修复时，可在软件内一键下载轻量本地模型：
> L123: ### 2. 连接本机已有的 Ollama 或 llama.cpp 服务

## 星数曲线

```mermaid
xychart-beta
    title "CacinieP/TeXada-Studio-with-agentskills 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29"]
    y-axis "stars" 1 --> 66
    line [6, 13, 17, 23, 28, 32, 36, 41, 45, 47, 49, 52, 54, 61, 61]
```

2026-11-10 6 → 2026-11-29 61（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ba0cc1c993c8` · [字段定义](../../DATASET.md)*
