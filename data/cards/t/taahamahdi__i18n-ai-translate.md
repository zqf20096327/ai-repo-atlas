# taahamahdi/i18n-ai-translate

⭐ 104 · TypeScript · GPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/taahamahdi/i18n-ai-translate) · 个人维护

**给开发者：用 AI 自动翻译 i18n 多语言文件的 CLI/库/GitHub Action**

面向应用国际化的自动翻译工具：将 i18next JSON、Gettext PO、Java properties、iOS .strings、Rails YAML、JS/TS 语言目录及 ICU MessageFormat 文件交给 ChatGPT、Gemini、Claude 或本地 Ollama 模型翻译，保留占位符、注释与结构。支持 diff 感知增量翻译（只译变更键）、check 模式审计既有翻译并接入 CI、翻译记忆缓存、术语表控制，最多并行翻译 20 个语言、支持 180+ 语言。提供 CLI、Node 库和 GitHub Action 三种使用方式，许可证为 GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 i18next JSON、PO、properties、.strings、YAML、JS/TS、ICU 等格式无损往返
- diff 感知增量翻译与 --cache 翻译记忆（跨引擎复用）
- check 模式输出结构化报告，退出码可接入 CI 门禁
- 支持 4 种引擎（chatgpt/gemini/claude/ollama）与术语表、上下文注入

## 适用场景

- 应用新增语言时批量生成 locale 文件
- PR 中英文源文件变更后自动翻译增量键
- CI 中审计既有翻译的漂移与缺失占位符

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Auto-translate i18n JSON and other locale files using AI.** Point it at one file or a whole directory and it machi
> L10: Works with **i18next-style JSON** out of the box, plus Gettext `.po`, Java `.properties`, iOS `.strings`, Rails YAM

## 星数曲线

```mermaid
xychart-beta
    title "taahamahdi/i18n-ai-translate 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-01", "2026-11-21", "2026-11-23", "2026-11-29"]
    y-axis "stars" 101 --> 105
    line [102, 103, 102, 103, 104, 104]
```

2026-10-27 102 → 2026-11-29 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4552dc8a5cae` · [字段定义](../../DATASET.md)*
