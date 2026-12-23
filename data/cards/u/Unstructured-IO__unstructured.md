# Unstructured-IO/unstructured

⭐ 16,021 · HTML · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Unstructured-IO/unstructured) · [官网](https://www.unstructured.io/) · 组织维护

**面向 LLM 的文档 ETL 库：把 PDF/HTML/Word 等转为结构化数据**

开源文档预处理工具库，提供摄取与解析组件，支持 PDF、HTML、Word 等多种文档类型，核心是 partition 函数——自动检测文件类型并路由到对应分区函数，输出结构化元素，面向 LLM 的数据处理流程。安装按文档类型提供 extras（如 [all-docs]、[docx,pptx]），也可通过官方 Docker 镜像运行；解析图片和 PDF 需系统级依赖 tesseract、poppler。官方同时提供商业 Transform v2 API 与 SaaS 平台，README 中给出两者基准对比。默认发送轻量遥测，可通过 DO_NOT_TRACK 环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 55,163 位贡献者
- 涨星:近 1 天 **+1**(自 20261016 起算)
- 安装:pypi 包 `unstructured` 月下载无数据

## 能力要点

- partition 函数自动检测文件类型并路由到对应的分区函数
- 按文档类型提供 pip extras，无需全部依赖
- 提供多平台 Docker 镜像（x86_64 与 Apple silicon），内置 Tesseract/Poppler/LibreOffice/libmagic 系统依赖
- 默认遥测可通过 DO_NOT_TRACK 或 SCARF_NO_ANALYTICS 关闭

## 适用场景

- 为 LLM 准备训练或检索用的结构化文档数据
- 批量解析 PDF/Word/HTML 等混合文档到统一元素格式
- 在容器中搭建可复现的文档解析环境

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L29: The `unstructured` library provides open-source components for ingesting and pre-processing images and text documen
> L97: - Install the Python SDK to support all document types with `pip install "unstructured[all-docs]"`

## 星数曲线

```mermaid
xychart-beta
    title "Unstructured-IO/unstructured 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 15746 --> 16046
    line [15771, 15777, 15788, 15793, 15800, 15803, 15805, 15808, 15812, 15815, 15817, 15819, 15821, 15828, 15837, 15845, 15849, 15851, 15910, 15960, 15975, 15984, 15987, 15990, 16002, 16010, 16021]
```

2026-11-24 15,771 → 2026-12-23 16,021（+250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cee1fe8801ad` · [字段定义](../../DATASET.md)*
