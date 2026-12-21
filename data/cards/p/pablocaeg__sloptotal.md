# pablocaeg/sloptotal

⭐ 284 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/pablocaeg/sloptotal) · [官网](https://sloptotal.com) · 个人维护

**自托管 AI 文本检测服务器：23 个引擎并行打分输出一个校准总分**

自托管的 AI 生成文本检测服务：粘贴文本、上传 PDF/Word/docx/txt/md 或给 URL，23 个独立检测引擎（神经网络分类器、统计检验、语言学启发式）并行评分，校准集成输出 0-100 总分与逐引擎可查的判定。本地 CPU 运行，扫描内容不离开本机；附带 MCP 工具（Claude Code/Cursor/VS Code/Claude Desktop）、JSON API、Chrome 扩展，以及对 Lovable/v0/Bolt 等 AI 应用构建器生成站点的指纹检测。准确率数字附公开基准 SlopBench 的语料与逐样本分数。约需 12 GB 内存、10 GB 磁盘，无需 GPU、账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个检测引擎并行评分，校准集成输出总分并可逐引擎查看
- 支持文本、URL 与 .pdf/.docx/.txt/.md 文档输入，附逐段落热力图 API
- 全部准确率数字在 SlopBench 公开基准上测量并发布语料与原始分数
- 提供 MCP 服务器、多语言客户端示例与 Chrome 扩展

## 适用场景

- 检查一段文本是否由 AI 生成，并查看各引擎的评分依据
- 检测某个网站是否由 Lovable/v0 等 AI 应用构建器生成
- 自托管环境下批量扫描 URL 或短文本片段
- 作为 MCP 工具接入 Claude Code 等编程助手调用检测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: give it a URL. Twenty-three independent AI detectors (neural classifiers,
> L22: It is a free, self-hosted, open-source alternative to hosted AI content
> L141: - **24 detection engines, one calibrated score.** DeBERTa and RoBERTa

## 星数曲线

```mermaid
xychart-beta
    title "pablocaeg/sloptotal 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 118 --> 299
    line [133, 134, 138, 144, 148, 150, 154, 155, 160, 167, 170, 176, 182, 190, 202, 211, 215, 223, 226, 236, 244, 248, 257, 265, 276, 284]
```

2026-11-22 133 → 2026-12-21 284（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `214761d73264` · [字段定义](../../DATASET.md)*
