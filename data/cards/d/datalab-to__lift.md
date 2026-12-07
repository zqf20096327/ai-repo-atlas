# datalab-to/lift

⭐ 1,298 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/datalab-to/lift) · [官网](https://www.datalab.to) · 组织维护

**从 PDF/图像按 JSON schema 提取结构化数据的 9B 视觉模型**

lift 是一个 9B 视觉模型工具，输入 PDF 或图像与 JSON schema，输出符合 schema 的 JSON，通过 schema 约束解码保证输出有效。支持两种推理方式：本地 HuggingFace 与远程 vLLM 服务器；提供 CLI（处理单文件、内联 schema 或整个目录）、Python API 与 Streamlit 编写的 Schema Studio 用于构建和测试 schema。代码 Apache 2.0，模型权重采用修改版 OpenRAIL-M 许可：研究/个人/融资低于 500 万美元的初创免费，竞争性使用或商用需另行许可。托管平台提供逐字段验证、引用与置信度分数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- schema 约束解码保证输出为合法 JSON
- 单次处理多页文档，支持跨页字段值
- hf/vllm 两种推理模式与 CLI/Python API
- vLLM 启动器自动按 GPU 显存调整批大小

## 适用场景

- 从发票、报告等文档按自定义 schema 抽取结构化字段
- 批量解析 PDF 目录并输出 JSON 结果
- 为 agent 流程提供可回溯到页面的文档提取数据

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: lift extracts structured JSON from PDFs and images by passing a schema. It's a 9B vision model that returns a JSON 
> L41: - Two inference modes: local (HuggingFace) and remote (vLLM server)

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/lift 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1187 --> 1310
    line [1197, 1281, 1283, 1284, 1285, 1286, 1287, 1288, 1292, 1297, 1298, 1300, 1299, 1298, 1298]
```

2026-11-07 1,197 → 2026-12-07 1,298（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b702269f5b9f` · [字段定义](../../DATASET.md)*
