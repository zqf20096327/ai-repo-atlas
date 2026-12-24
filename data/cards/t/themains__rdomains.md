# themains/rdomains

⭐ 59 · R · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/themains/rdomains) · [官网](https://themains.github.io/rdomains/) · 组织维护

**R 包：网站内容分类与域名类别清单查询**

面向研究者的 R 包，采集网站内容并用 piedomains 分类，另提供多个域名清单查询（UT1/Shalla/DMOZ/Steven Black/大学目录）、VirusTotal 厂商标签，以及仅凭域名的 LLM 推断（经 ellmer 支持多家供应商）。所有分类器返回统一 18 列结果结构，保留来源与失败原因。内容分类需 Python 环境与 piedomains>=0.18.1，浏览器渲染需 headless Chromium；默认模型为固定 44 标签 checkpoint（基于 mmBERT-base）。CRAN 与 GitHub 开发版均可安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种分类来源：内容模型、域名清单、VirusTotal、LLM 名称推断，输出统一结构
- 无浏览器路径 collect_content() 抓取静态 HTML 并检查重定向私网地址
- 批处理 API 模式支持 state_file 中断恢复，重复调用不重复计费
- 默认 44 标签模型权重可缓存离线推理

## 适用场景

- 批量给域名清单打内容类别标签
- 查询域名是否在黑名单或大学目录中
- 结合安全厂商报告做域名风险核查

## 场景标签

`科研工具` `网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: `rdomains` collects website content and classifies it with
> L22: |What category does a name suggest?|`llm_cat()`, `openai_cat()`, `claude_cat()`|Name-only inference; no page fetch|
> L138: The LLM functions run on ellmer: the reply is

## 星数曲线

```mermaid
xychart-beta
    title "themains/rdomains 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-25 59 → 2026-12-24 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8c5df32f65ad` · [字段定义](../../DATASET.md)*
