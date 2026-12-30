# JunjoSick/bookforge

⭐ 20 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/JunjoSick/bookforge) · 个人维护

**面向读者与开发者的 EPUB 书籍 LLM 翻译工具**

Rust 编写的 EPUB 翻译引擎：将 EPUB 解析为经过验证的 JSON 载荷，模型只接收纯文本，标记、脚注、链接与文档结构由确定性代码校验重组，畸形模型输出可重试。提供 CLI 与本地浏览器向导两种使用方式，支持分句检查点、断点续翻、成本估算、Book Bible 术语预提取、两轮编辑审校，并可从 PDF 摄入转 EPUB、生成带章节的有声书（m4b）。API key 仅存于本地会话内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EPUB 结构由确定性 Rust 代码管理，模型只见纯文本载荷
- SQLite 检查点存储，支持暂停/恢复/重试与任务预算控制
- 支持 DeepSeek/OpenRouter/Anthropic/Gemini 及任意 OpenAI 兼容端点
- Book Bible 术语与风格提取、两轮 Smart Editorial Reviewer 审校

## 适用场景

- 用 LLM 批量翻译 EPUB 电子书并保留原排版结构
- 为家人朋友翻译外文书籍，通过浏览器向导操作
- 翻译后做全书一致性审校与逐段批改
- 将翻译后的书生成章节化有声书

## 场景标签

`语音合成` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L3: BookForge is the EPUB translation engine that keeps the LLM away from your document structure. It parses EPUBs into 
> L21: BookForge v3.0.0 is usable for EPUB translation, PDF-to-EPUB ingestion, and

## 星数曲线

```mermaid
xychart-beta
    title "JunjoSick/bookforge 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-26", "2026-12-30"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-01 18 → 2026-12-30 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `417c5b8110a6` · [字段定义](../../DATASET.md)*
