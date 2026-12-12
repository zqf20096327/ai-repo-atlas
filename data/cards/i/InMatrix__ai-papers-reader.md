# InMatrix/ai-papers-reader

⭐ 33 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/InMatrix/ai-papers-reader) · [官网](https://ai-papers-reader.taodong.net/) · 个人维护

**为研究者生成每周 AI 论文个性化摘要的 agent**

每周五经 GitHub Actions 自动运行：从 Hugging Face Daily Papers API 获取最新论文元数据，由可选的 Gemini、DeepSeek 或 Claude 模型按提示词中的主题筛选并总结相关论文，生成 markdown 摘要并经 Netlify 部署为静态网站。用户通过 fork 仓库并编辑提示词模板自定义关注主题；provider 与模型经 config.yaml 或 CLI 参数选择，凭据存于 .env 或 GitHub 仓库 secret（Claude 走 Workload Identity Federation 免 secret）。PDF 处理有页数与 15 MiB 限制，扫描版 PDF 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每周五 GitHub Actions 自动抓取 Hugging Face Daily Papers 并生成摘要
- provider 可配置：Gemini / DeepSeek / Claude，模型经 config.yaml 或 CLI 覆盖
- PDF 按页数/大小上限截取正文，超过限制时以节选生成摘要并标注覆盖页码
- Claude 路径经 Workload Identity Federation 认证，并打印 token 用量与成本估算

## 适用场景

- 每周自动获取我关注主题的 AI 论文摘要
- fork 后改提示词，跟踪我自己的研究方向
- 在 GitHub Actions 中低成本自动化论文简报发布

## 场景标签

`科研工具` `文档解析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2: AI Papers Reader is an AI agent that brings you weekly digests of latest AI papers, customizable to topics you care 
> L11: * Google Gemini, DeepSeek, or Claude: The selected LLM processes paper metadata, identifies papers relevant to the 

## 星数曲线

```mermaid
xychart-beta
    title "InMatrix/ai-papers-reader 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-12-06", "2026-12-12"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-13 31 → 2026-12-12 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `02bd67f32978` · [字段定义](../../DATASET.md)*
