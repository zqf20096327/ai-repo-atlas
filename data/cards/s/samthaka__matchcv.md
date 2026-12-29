# samthaka/matchcv

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/samthaka/matchcv) · 个人维护

**求职者简历构建与职位描述匹配平台**

npm workspaces 单仓项目，含 React 前端与 Express API。核心功能：解析上传的 PDF/DOCX 简历并经 Gemini 生成结构化草稿；内置模板与 ATS 检查的简历编辑器，支持导出可选择文本的 PDF；职位匹配由 Groq 做首轮需求抽取与加权覆盖打分，低置信时转 Gemini 生成改写建议，输出 matchScore 与拟议简历。运行需 Node 20.19+、本地 MongoDB 与 Redis，并配置 GEMINI/GROQ API key；上传文件在内存处理不落盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/DOCX 简历解析，Gemini 生成结构化草稿，文件内存处理不存储
- Groq 首轮 + Gemini 兜底的两段式职位匹配与加权覆盖率打分
- 内置模板、ATS 检查与可选择文本 PDF 导出
- O*NET 派生技能分类库及幂等同步脚本，Groq 可自动补充条目

## 适用场景

- 将简历与职位描述对比，找出缺失关键词并改写要点
- 用模板编辑并导出 ATS 友好的简历 PDF
- 聚合公开招聘数据查看热门技能趋势

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: MatchCV is an AI-powered resume matching and analytics platform. This repository
> L85: PDF is recommended for ATS-friendly sharing. The API extracts text, sends it to
> L122: saved `resumeId` and raw `jobDescriptionText`. Groq performs the first pass:

## 星数曲线

```mermaid
xychart-beta
    title "samthaka/matchcv 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-05 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4c82636a7f42` · [字段定义](../../DATASET.md)*
