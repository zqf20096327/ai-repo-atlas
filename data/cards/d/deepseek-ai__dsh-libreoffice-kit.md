# deepseek-ai/dsh-libreoffice-kit

⭐ 245 · JavaScript · MPL-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/deepseek-ai/dsh-libreoffice-kit) · [官网](https://deepseek.com/harness/) · 组织维护 · 中文 README

**Node.js 的 Office 文档转 PDF/渲染/编辑库，注重字体控制**

@deepseek-ai/libreoffice-kit 是 DeepSeek Harness 的内部组件，以 npm 包形式提供 Node.js 中的 Office 文档处理：DOCX/XLSX/PPTX 转换为 PDF、电子表格重算、直接 PNG 渲染，以及经 editor 入口的持久化原生编辑。核心机制是裁剪版 LibreOffice 引擎按平台预编译分发（macOS/Windows/Linux 原生引擎与可移植 WASM 引擎），无需编译或依赖本机 LibreOffice；提供系统/自定义字体目录发现、字体替换组配置与 missingFonts 缺失字体报告。不捆绑字体，部署方需自行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预编译 LibreOffice 引擎按平台分发，安装与转换均不编译、不下载额外引擎
- 字体发现、可配置替换组（如 Carlito 对应 Calibri）与 missingFonts 报告
- 支持 OLE 二进制 .doc/.xls/.ppt（Office 97–2003）转换
- 原生引擎可选 Skia Ganesh/Graphite GPU 绘制后端并显式报告解析结果

## 适用场景

- 在 Node.js 服务中把 Office 文档转换为 PDF
- 桌面应用中渲染文档页面为 PNG 或编辑 DOCX/XLSX/PPTX
- 批量文档处理任务中重算电子表格公式

## 场景标签

 · 领域:文档处理/办公自动化

## 证据(README 行号)

> L2: description: "Font-friendly Office-to-PDF conversion in Node.js, with prebuilt LibreOffice engines."
> L10: **Font-friendly Office conversion, rendering, and native editing in Node.js.** `0.2.5` provides persistent DOCX, XL
> L22: Requires Node.js **22.19.0 or newer**. Install `0.2.5` with its optional engines once it is published. Before publi

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/dsh-libreoffice-kit 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 192 --> 249
    line [196, 211, 212, 215, 218, 220, 221, 223, 224, 225, 226, 227, 239, 242, 245, 245]
```

2026-11-07 196 → 2026-12-07 245（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `fc192573ba37` · [字段定义](../../DATASET.md)*
