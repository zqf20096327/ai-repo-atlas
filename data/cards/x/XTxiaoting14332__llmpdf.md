# XTxiaoting14332/llmpdf

⭐ 7 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/XTxiaoting14332/llmpdf) · [官网](https://llmpdf.n1ghtw1nd.com) · 个人维护 · 中文 README

**把小型中文聊天模型嵌入 PDF 并用阅读器 JS 引擎运行的演示**

概念验证项目：将 27.26M 参数 decoder-only 模型（自定义 TGQ8 量化）、BPE 分词器、纯 JS 推理运行时、AcroForm 聊天界面及 3,943 张中文维基知识卡片打包进单个 PDF，在 PDF 阅读器的 JavaScript 引擎中本地推理，运行时无网络访问。检索为确定性的本地实体匹配，命中直接答卡片内容，未命中回退 27M 模型。需 Firefox/Chromium 等阅读器打开，模型与 PDF 资产经 GitHub Release 分发；声明为窄域玩具模型，非通用对话替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型、分词器、推理运行时与聊天 UI 全部封装在单个 PDF 文件内
- 内嵌中文维基知识卡片，确定性本地检索，运行时无网络访问
- 纯 JavaScript TGQ8 推理运行时，Node.js 下无 npm 依赖可运行
- 提供训练/评估脚本与 PDF 重建流程（make build-pdf）

## 适用场景

- 在 PDF 阅读器里离线演示小型语言模型推理
- 研究在 PDF /JS 流中嵌入大型 JS 载荷的技术
- 复现或评测窄域中文问答小模型
- 部署静态演示页（Vercel）分发该 PDF

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A proof-of-concept that embeds a small Chinese chat model directly into a PDF file and runs it with the PDF viewer's
> L18: - a pure-JavaScript transformer inference runtime;
> L107: - no network access is used at runtime.

## 星数曲线

```mermaid
xychart-beta
    title "XTxiaoting14332/llmpdf 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-12"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-11-30 4 → 2026-12-12 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c6baa561521a` · [字段定义](../../DATASET.md)*
