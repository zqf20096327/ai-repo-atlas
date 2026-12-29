# JordanCoin/openfoia

⭐ 14 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/JordanCoin/openfoia) · 个人维护

**为记者/研究者提供的本地优先 FOIA 调查工具，含实体抽取与请求跟踪**

本地运行的公共记录调查工具：从 MuckRock、DocumentCloud、CIA FOIA 阅览室、国家档案馆等来源检索并下载文档，PDF 文本抽取由一个零依赖的编译二进制完成，仅乱码/纯图像页走 Tesseract OCR。实体抽取分四层回退（LLM→GLiNER→spaCy→regex，regex 无需任何模型）。内置美国联邦及 51 个州司法辖区的法规、时限与申诉路径，跟踪请求期限，生成带引用的调查报告。数据以 SQLCipher 加密存储，支持便携模式与三遍覆写的取证清除。提供 CLI、Claude Code 插件与本地 MCP server 三种使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层实体抽取回退链（LLM/GLiNER/spaCy/regex），regex 层无模型可用
- 联邦 FOIA 加 50 州与 DC 的法规库，含时限/费用/申诉路径计算
- 加密存储、便携 USB 模式与三遍覆写取证清除
- 本地 MCP server 与 Claude Code 插件两种 agent 接入方式

## 适用场景

- 在离线/高敏感环境下完成文件调查并可彻底清除痕迹

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Local-first investigation toolkit for journalists, researchers, and citizens.**
> L63: |**Entity extraction**|Four tiers, LLM, GLiNER, spaCy, regex, each falling back to the next. Regex always works, wi
> L121: `regex`), or set `OPENFOIA_AI_PROVIDER=none`, which wins over any API key

## 星数曲线

```mermaid
xychart-beta
    title "JordanCoin/openfoia 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-11-30 15 → 2026-12-29 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `50bab6ddd385` · [字段定义](../../DATASET.md)*
