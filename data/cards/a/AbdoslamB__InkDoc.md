# AbdoslamB/InkDoc

⭐ 63 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/AbdoslamB/InkDoc) · [官网](https://abdoslamb.github.io/InkDoc) · 个人维护

**本地把各类文档转成 AI 可用 Markdown 的桌面应用**

统一的桌面工作台与本地 REST API，把 Microsoft MarkItDown、Docling、自研 Markit 引擎和 GLM-OCR 四条转换路线整合为一个流水线：支持拖入文件、目录或 URL，按文件自动分派引擎，转换结果带防冲突命名自动保存。提供 macOS/Linux/Windows 安装包，无需 Python；内置 FastAPI 后端与无头服务器模式；更新流程带 Ed25519 签名校验、SHA-256 校验与构建来源证明。Docling 与 GLM-OCR 为应用内可选下载的引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四引擎转换流水线：MarkItDown、Docling、Markit、GLM-OCR，Auto 按文件自动分派
- 本地 REST API（FastAPI）：流式上传、URL 转换、Swagger 文档与无头服务器模式
- PDF 缺文本检测：转换不完整时告警并一键修复
- 带 Ed25519 签名与 SHA-256 校验的更新验证流程

## 适用场景

- 批量把 Word/PPT/HTML 等文档转成 Markdown 供 LLM 使用
- 扫描版 PDF 和图片用 GLM-OCR 引擎做识别转换
- 通过本地 API 在 CI/CD 管道中做无头文档转换

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: A unified desktop workbench and local REST API that bridges **Microsoft MarkItDown**, **Docling**, a broad-format **
> L137:  Intelligently dispatches between Microsoft MarkItDown (fast everyday documents), Docling (deep layout analysis an

## 星数曲线

```mermaid
xychart-beta
    title "AbdoslamB/InkDoc 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-21", "2026-11-27", "2026-11-30"]
    y-axis "stars" 56 --> 64
    line [57, 58, 59, 57, 60, 61, 62, 63, 63]
```

2026-10-28 57 → 2026-11-30 63（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `13b71f5ff39a` · [字段定义](../../DATASET.md)*
