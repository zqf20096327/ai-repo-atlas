# CacinieP/TeXada-Studio-with-agentskills

⭐ 55 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/CacinieP/TeXada-Studio-with-agentskills) · [官网](https://github.com/CacinieP/TeXada-Studio-with-agentskills/blob/main/docs/local-studio.md) · 个人维护 · 中文 README

**本地 LaTeX 工作台：编辑编译、图片识别导入与人工审阅修复**

完全在本机运行的 LaTeX 写作与审阅桌面应用，将源码编辑、离线中文 PDF 编译预览、公式/表格语法检查、图片与 PDF 识别导入（OCR 转 LaTeX）整合在单窗口。修复遵循「检查→生成对比候选→用户确认」流程，确定性规则先行，剩余问题请求本地模型并经防篡改守卫拦截。桌面版自带 Tectonic 编译器与 30 余宏包，AI 模型不捆绑、可一键下载；仅限连接 127.0.0.1 本机模型服务。AGPL-3.0-only。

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

- macOS（Apple Silicon）与 Windows 桌面安装包，内置 Tectonic 编译器、宏包与中文字体
- 图片/扫描 PDF 逐页识别为 LaTeX 草稿，原图与转写对照校勘
- 修复候选左右对比审阅，防篡改守卫拦截改动数字/变量/正负号的建议
- 本地模型一键下载（MiniCPM-V 两个档位），或连接本机 Ollama/llama.cpp 服务

## 适用场景

- 将讲义照片或扫描 PDF 转成可编辑的 LaTeX 草稿并逐页校订
- 离线编写与编译中文 LaTeX 文档并实时预览 PDF
- 对存在语法残缺的公式与表格生成修复候选后人工确认采用

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: **TeXada Studio** 是一款完全运行在你自己电脑上的 **本地 LaTeX 写作、图片/PDF 识别导入与智能审阅工作台**。
> L44: |使用场景|不安装 AI 模型（开箱即用）|开启本地 AI 模型后|
> L106:  - 软件会先用确定性规则瞬间修好明确的括号配对、标量合计错误与不可见零宽字符（无需调用模型）；

## 星数曲线

```mermaid
xychart-beta
    title "CacinieP/TeXada-Studio-with-agentskills 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-20", "2027-01-01"]
    y-axis "stars" 54 --> 62
    line [61, 56, 55, 55]
```

2026-12-02 61 → 2027-01-01 55（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7d07d27686f4` · [字段定义](../../DATASET.md)*
