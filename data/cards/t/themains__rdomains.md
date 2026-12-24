# themains/rdomains

⭐ 59 · R · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/themains/rdomains) · [官网](https://themains.github.io/rdomains/) · 组织维护

**R 包：对网站域名做内容分类与多源类别查询**

以 R 包形式提供网站域名分类：抓取页面静态 HTML 或无头浏览器渲染后经 piedomains 模型（44 类、基于 mmBERT）输出类别；也可查询 UT1、StevenBlack、Shalla、DMOZ、大学域名等清单成员关系，或调用 VirusTotal 厂商标签；另支持仅凭域名经 OpenAI/Anthropic 等 LLM 推断类别。所有分类器返回统一的 18 列结果结构，保留输入、来源、标签与失败原因，支持批处理断点续跑与缓存。内容分类路径需 Python 3.13+ 与 reticulate。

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

- 多来源分类：内容模型、5 类域名清单、VirusTotal、LLM 名称推断
- 所有分类器返回统一 18 列结构，保留来源分类体系不强行映射
- LLM 批处理模式可中断续跑，重复调用不重复计费
- 无头 Chromium 渲染 JS 页面并应答 cookie 弹窗、遵循 robots.txt

## 适用场景

- 批量对一批域名判定内容类别用于研究数据集
- 检查某域名是否出现在广告/恶意软件封锁清单中
- 按历史日期对网页存档快照做分类复现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: `rdomains` collects website content and classifies it with
> L17: |What does this page contain now?|`collect_content()` then `pie_cat()`|Fetched static HTML|
> L103: The default model is the pinned 44-label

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `463c5c3936aa` · [字段定义](../../DATASET.md)*
