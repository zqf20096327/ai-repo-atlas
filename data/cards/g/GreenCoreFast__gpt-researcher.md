# GreenCoreFast/gpt-researcher

⭐ 441 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/GreenCoreFast/gpt-researcher) · [官网](https://greencorefast.github.io/gpt-researcher/) · 组织维护

**面向分析人员的 Windows 桌面工具：多步网页检索并生成带引证报告**

一个 Windows 10/11 独立桌面应用，用户输入开放式问题后由多步网页搜索生成带引用的研究报告。工作流包含新建 Research Task、设定检索深度（如 Medium）、Source Trace 视图中剔除弱来源或重复来源并重跑受影响步骤、Task Queue 中追加子问题只重跑该分支，最终以 Markdown 或 PDF 导出，支持 Citation Footnotes 引用格式与 References 标签检查失效链接。偏好设置中可固定引用格式与默认搜索深度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多步网页搜索生成带引证的研究报告
- Source Trace 视图可剔除弱/重复来源并重跑受影响步骤
- Task Queue 支持追加子问题仅重跑单个分支
- 导出 Markdown 或 PDF，支持脚注式引用与链接检查

## 适用场景

- 把销售团队的开放性问题转成带出处的简报文档
- 追踪竞品定价页等公开网页变化
- 为客户生成可直接交付的 PDF 引证报告

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5:  Gpt Researcher - AI research assistant, multi-step web search, cited reports, Windows desktop
> L27: Most mornings start with two or three open questions from sales, things like who just raised a round in a niche or 
> L61: Gpt Researcher is a standalone Windows application. Windows, OpenAI, and any cited third-party services are tradema

## 星数曲线

```mermaid
xychart-beta
    title "GreenCoreFast/gpt-researcher 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 480
    line [49, 190, 267, 379, 441, 441]
```

2026-12-24 49 → 2026-12-29 441（+392）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `54f2f042e695` · [字段定义](../../DATASET.md)*
