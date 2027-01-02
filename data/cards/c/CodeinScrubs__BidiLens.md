# CodeinScrubs/BidiLens

⭐ 17 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CodeinScrubs/BidiLens) · [官网](https://codeinscrubs.github.io/BidiLens/) · 个人维护

**为 AI 聊天等混排文本场景提供正确双向文字渲染的工具库**

离线、基于 Unicode 标准的双向文本工具包，覆盖 AI 聊天、Markdown、流式界面、Web、Android、iOS、Windows 等场景。核心机制：按块解析基础方向（content-majority 等多种策略）、识别技术 token 并作行内隔离、支持流式稳定输出、隐藏 bidi 控制符审计（SARIF 诊断）。不改写源文本，运行时无需 LLM 或网络。npm 提供 12 个 JS 包，Android 发布于 Maven Central，Swift/.NET/Rust 仅有源码级集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- content-majority 方向策略：排除技术 token 后按自然语言内容判定段落方向
- 流式渲染支持带检查点的 Markdown-It 与 chunk-invariant 终态快照
- 隐藏 bidi 控制符安全审计，支持 SARIF 兼容诊断
- 948 条 schema 校验的方向测试语料与属性随机分块测试

## 适用场景

- AI 聊天界面正确渲染波斯语/阿拉伯语/希伯来语与英文混排的模型输出
- Markdown 文档渲染器处理混合方向的段落、列表与表格
- 安全团队审计源码中不可见的 bidi 控制字符（Trojan Source 类风险）
- 为上游 RTL 修复构建回归测试证据

## 场景标签

 · 领域:国际化/文本渲染基础设施

## 证据(README 行号)

> L117: BidiLens is an offline, standards-first toolkit for mixed right-to-left and
> L182: |Language detection|Adds model/runtime dependencies and can still miss code-heavy prose|Uses deterministic Unicode
> L191: - AI chat and assistant interfaces rendering multilingual model output;

## 星数曲线

```mermaid
xychart-beta
    title "CodeinScrubs/BidiLens 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2027-01-02"]
    y-axis "stars" 12 --> 18
    line [13, 16, 17, 17]
```

2026-12-04 13 → 2027-01-02 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b2c51f32d0ed` · [字段定义](../../DATASET.md)*
