# themains/rdomains

⭐ 59 · R · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/themains/rdomains) · [官网](https://themains.github.io/rdomains/) · 组织维护

**给科研用户提供网站域名内容分类与域名类别查询的 R 包**

R 包 rdomains 抓取网页静态 HTML 并通过 piedomains 模型对网站内容分类，同时提供多类域名清单查询（UT1、Steven Black、Shalla、DMOZ、大学名录）、VirusTotal 厂商标签查询，以及仅凭域名的 LLM 推断（经 ellmer 接 OpenAI、Anthropic 等）。默认模型为固定的 44 类 checkpoint，基于 mmBERT-base，权重首次使用时从 Hugging Face 下载。所有分类器返回统一的 18 列结果结构，保留原始标签分类体系，支持批量任务中断续跑与缓存。内容分类路径需 Python 环境（reticulate + piedomains≥0.15.0），清单查询与 API 路径无需 Python。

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

- 内容分类与名单查询、安全厂商报告、LLM 名称推断多源可组合
- 44 类固定 checkpoint 基于 mmBERT-base，权重可离线缓存
- 统一 18 列结果结构，保留各来源标签体系并记录失败原因
- 批量 API 任务可中断后重跑同一调用收集结果，不重复计费

## 适用场景

- 为研究项目批量分类网站内容并留存证据
- 查询某域名是否出现在广告拦截或大学域名清单中
- 仅凭域名名称用 LLM 批量推断类别

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: `rdomains` collects website content and classifies it with
> L17: |What does this page contain now?|`collect_content()` then `pie_cat()`|Fetched static HTML|

## 星数曲线

```mermaid
xychart-beta
    title "themains/rdomains 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-23 59 → 2026-12-22 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `215e47d921c4` · [字段定义](../../DATASET.md)*
