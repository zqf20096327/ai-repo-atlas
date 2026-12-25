# Unstructured-IO/unstructured

⭐ 16,025 · HTML · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Unstructured-IO/unstructured) · [官网](https://www.unstructured.io/) · 组织维护

**把 PDF/HTML/Word 等文档转为结构化数据的 ETL 库，供 LLM 数据流程使用**

开源文档摄取与预处理组件库：通过 partition 函数自动检测文件类型并路由到对应分区函数，将 PDF、HTML、Word、PPT、邮件等转换为结构化元素输出；本地处理图像与 PDF 需安装 tesseract、poppler 等系统依赖。库本身完全免费，另有 Transform v2 API（SaaS）提供更高精度的模型输出，README 附两者的准确率基准对比。支持 Docker 镜像运行、pip 按文档类型安装 extras。默认发送遥测数据，可通过 DO_NOT_TRACK 等环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- partition 函数自动检测文件类型并路由到对应分区函数
- Docker 镜像支持 x86_64 与 Apple silicon，含 Tesseract/Poppler/LibreOffice 系统依赖
- 按文档类型的 pip extras（docx/pptx/pdf 等）按需安装依赖
- 默认遥测可通过 DO_NOT_TRACK/SCARF_NO_ANALYTICS 关闭

## 适用场景

- 为 LLM 应用预处理 PDF/Word 等文档语料
- 批量将非结构化文档转换为结构化元素
- 结合 LangChain 构建文档问答流水线

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L29: The `unstructured` library provides open-source components for ingesting and pre-processing images and text documen
> L32: > **The open-source library is, and will stay, completely free.** If you need higher-quality output, though, our la

## 星数曲线

```mermaid
xychart-beta
    title "Unstructured-IO/unstructured 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15765 --> 16048
    line [15788, 15793, 15800, 15803, 15805, 15808, 15812, 15815, 15817, 15819, 15821, 15828, 15837, 15845, 15849, 15851, 15910, 15960, 15975, 15984, 15987, 15990, 16002, 16010, 16021, 16018, 16025]
```

2026-11-26 15,788 → 2026-12-25 16,025（+237）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ec912bb7b19a` · [字段定义](../../DATASET.md)*
