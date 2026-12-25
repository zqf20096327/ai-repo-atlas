# themains/rdomains

⭐ 59 · R · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/themains/rdomains) · [官网](https://themains.github.io/rdomains/) · 组织维护

**给研究者用的 R 包：对域名/网站内容做类别分类与清单查询**

R 包，提供多来源的域名分类：抓取页面静态 HTML 或存档快照后调用 piedomains 管线分类（默认固定 44 标签的 mmBERT 检查点，headless Chromium 渲染、回答 cookie 弹窗、遵守 robots.txt、存档回退）；支持 UT1/Steven Black/Shalla/DMOZ/大学域名清单查询与 VirusTotal 厂商报告；另通过 ellmer 调 OpenAI/Anthropic 等 LLM 仅按域名名称推断类别，支持批处理作业、限速与断点续跑。所有分类器返回统一的 18 列结果结构并保留来源与失败原因。内容分类需 Python 3.13+ 与 reticulate；清单查询与 API 调用无需 Python。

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

- 多来源分类：piedomains 内容分类、5 类域名清单查询、VirusTotal 报告
- LLM 名称推断经 ellmer 接入 OpenAI/Anthropic，结构化输出约束到类别词表
- 批处理模式支持中断恢复，重复调用不再重复付费
- 统一 18 列结果结构，保留来源分类体系与失败原因

## 适用场景

- 批量给域名列表标注内容类别用于研究
- 查某个域名出现在哪些屏蔽/分类清单中
- 按历史日期对网页存档快照做分类
- 用 LLM 仅凭域名名称快速推断类别

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L7: `rdomains` collects website content and classifies it with
> L17: |What does this page contain now?|`collect_content()` then `pie_cat()`|Fetched static HTML|
> L103: The default model is the pinned 44-label

## 星数曲线

```mermaid
xychart-beta
    title "themains/rdomains 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-26 59 → 2026-12-25 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9b1417b9c099` · [字段定义](../../DATASET.md)*
