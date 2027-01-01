# TBI-AI-Incubator/codify

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/TBI-AI-Incubator/codify) · [官网](https://codify.centreai.global) · 组织维护

**把国家法规扫描件转成 Akoma Ntoso 结构化 XML 的流水线工具**

Codify 将一国立法文本转为结构化、可引用、机器可读的法律数据：读取扫描公报、PDF、纯文本和出版商 XML，输出 OASIS Akoma Ntoso XML 标准，并通过命令行、HTTP API、面向 AI agent 的 MCP 服务器和本地 Web 应用提供存储、检索与比对。按辖区配置的规则识别法律结构并生成条款标识符；扫描页需用户自选的视觉模型转录，每次运行保留证据（页面图像、转录文本、判定与评分）供人工核对。开源源码核心以 codify-core 发布于 PyPI（Apache 2.0），另有托管版 Codify Platform。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持扫描公报、PDF、纯文本、出版商 XML 多种输入，输出 Akoma Ntoso XML
- 按辖区配置规则自动识别法律结构并生成条款标识符
- 每次运行保留页面图像、转录文本与判定等证据以供核对
- 同时提供 CLI、HTTP API、MCP 服务器与本地 Web 应用四种访问方式

## 适用场景

- 把纸质公报中的法律扫描件整理成结构化法律数据库
- 为法律文本建立可引用的条款标识与检索服务
- 通过 MCP 服务器让 AI agent 读取结构化法规

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: an identifier built from its place in the law. A model you choose reads scanned pages,
> L53: - Scanned pages need a vision-capable model behind an OpenAI-compatible endpoint; there

## 星数曲线

```mermaid
xychart-beta
    title "TBI-AI-Incubator/codify 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0192f8ea39c5` · [字段定义](../../DATASET.md)*
