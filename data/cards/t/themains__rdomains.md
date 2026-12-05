# themains/rdomains

⭐ 59 · R · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/themains/rdomains) · [官网](http://themains.github.io/rdomains/) · 组织维护

**R 包：抓取网页内容并对域名进行分类与类别查询**

以 R 包形式提供域名分类工具集：抓取静态 HTML 后用 piedomains 模型（默认 44 类、基于 mmBERT-base 的 checkpoint）分类当前或存档页面；提供 UT1、Steven Black、Shalla、DMOZ、大学域名等多个域名清单查询与 VirusTotal 厂商标签查询；另可通过 OpenAI/Anthropic 仅凭域名名称推断类别，回复经结构化输出约束到类别词表。统一 18 列结果结构，保留来源与失败原因。模型权重首次使用时从 Hugging Face 下载；面向科研用户做域名内容分类。README 提醒应对标签做独立核验。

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

- 内容分类基于 44 标签的 piedomains 文本 checkpoint，权重从 Hugging Face 下载并支持离线缓存
- 多来源域名清单查询（UT1/Steven Black/Shalla/DMOZ/大学名录）保留各自分类体系
- OpenAI/Anthropic 名称推断经结构化输出约束，支持 batch/parallel/sequential 三种调用模式
- 所有分类器返回同一 18 列结果结构，保留失败原因与模型标识

## 适用场景

- 为一批域名批量获取内容类别标签
- 查询某域名是否出现在安全或历史分类清单中
- 获取某日期网页存档的历史类别
- 用 API 凭域名名称推断类别，不抓取页面

## 场景标签

`科研工具` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: `rdomains` collects website content and classifies it with
> L16: |What does this page contain now?|`collect_content()` then `pie_cat()`|Fetched static HTML|
> L74: The default model is the pinned 44-label

## 星数曲线

```mermaid
xychart-beta
    title "themains/rdomains 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-02 59 → 2026-12-05 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6e9d77ba2838` · [字段定义](../../DATASET.md)*
