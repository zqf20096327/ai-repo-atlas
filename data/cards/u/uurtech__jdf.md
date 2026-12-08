# uurtech/jdf

⭐ 87 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/uurtech/jdf) · [官网](https://jdf.dev) · 组织维护

**面向 AI 时代的 JSON 文档格式及阅读/嵌入/转换工具**

JDF 定义一种以 JSON 存储的文档格式（含嵌入资源的 .jdfx zip 包），提供三个运行面：JDF Reader 桌面应用（macOS/Windows/Linux）支持渲染、就地编辑、导入 PDF/Markdown 并导出 PDF；jdf.js 库用于网页嵌入渲染；CLI 支持 JSON Schema 校验与 PDF/MD/JSON→JDF 转换，并带 chunk 与 embed 子命令。README 声称该格式便于 grep、git diff 与 LLM 读取；.dmg 未签名，macOS 首次启动需手动移除隔离属性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .jdf 为纯 JSON，可用文本编辑器、grep、git diff 直接操作
- 三运行面：桌面 Reader（读/编辑/导入导出）、jdf.js 网页嵌入、CLI 校验转换
- JSON Schema 验证结构并提供 IDE 自动补全
- CLI 提供 chunk 与 embed 子命令

## 适用场景

- 在网页中嵌入可渲染的文档
- 将现有 PDF/Markdown 转换为结构化 JSON 文档
- 让 LLM 直接读取结构化文档源码

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L6: A JSON document format built for the AI era. PDFs were designed for humans and printers; JDF is designed for the sys
> L16: |**`@uurtech/jdf-cli`**|CLI — validate, convert PDF/JSON/MD→JDF, and RAG-native `chunk` + `embed`|`brew tap uurtech

## 星数曲线

```mermaid
xychart-beta
    title "uurtech/jdf 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-11-08 87 → 2026-12-08 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a88a5636fd71` · [字段定义](../../DATASET.md)*
