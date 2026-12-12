# Mozilla-Data-Collective/datacollective-python

⭐ 31 · Python · MPL-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Mozilla-Data-Collective/datacollective-python) · [官网](https://mozilla-data-collective.github.io/datacollective-python/) · 组织维护

**Mozilla Data Collective 数据集的官方 Python SDK**

Mozilla Data Collective 平台的官方 Python 客户端库：下载/上传数据集、浏览检索公共目录、加载为 pandas 或 HuggingFace 对象，并提供断点续传下载与并发分片上传。供需要以编程方式访问 MDC 数据集（含 ASR 语音、多语言语料）的开发者使用；需在平台注册并使用 API key，SDK 处于 0.X.X 版本且声明存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 下载支持断点续传，可先下载样例评估
- 加载为 pandas DataFrame 或 HuggingFace Dataset 对象
- 无需 API key 即可浏览/检索公共目录
- 程序化提交上传：设置元数据、上传归档、发送审核

## 适用场景

- 从 Python 下载 Mozilla Data Collective 数据集到本地
- 把语音数据集直接加载进 HuggingFace Dataset 工作流
- 以编程方式提交并上传数据集到 MDC 平台

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: The official Python SDK for accessing and contributing to the Mozilla Data Collective platform.
> L18: - **Load datasets into pandas DataFrames or HuggingFace `Dataset` objects**, with optional lazy audio decoding.

## 星数曲线

```mermaid
xychart-beta
    title "Mozilla-Data-Collective/datacollective-python 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-13 31 → 2026-12-12 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `43d97862e28c` · [字段定义](../../DATASET.md)*
