# datalab-to/lift

⭐ 1,303 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/datalab-to/lift) · [官网](https://www.datalab.to) · 组织维护

**按 JSON schema 从 PDF/图片抽取结构化数据的 9B 视觉模型**

lift 是 Datalab 开源的 9B 视觉模型与 Python 工具：传入 JSON Schema 后从 PDF/图片返回符合 schema 的 JSON，schema-constrained decoding 保证输出合法。提供 vLLM（默认，Docker 部署）与 HuggingFace 本地两种推理模式、CLI、Python API，以及 Streamlit 版 Schema Studio 用于构建与测试 schema。代码 Apache 2.0，模型权重为修改版 OpenRAIL-M，限制商业用途；更大规模商用需另行授权。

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

- schema-constrained decoding 保证输出匹配 JSON Schema
- 两种推理模式：本地 HuggingFace 与远程 vLLM server
- CLI 与 Python API 支持单文件、整目录与多页文档单次抽取
- lift_vllm 按 GPU VRAM 自动调整 batch，支持 h100/a100/l40s 等 GPU

## 适用场景

- 从发票、表单等文档按自定义 schema 批量抽取结构化字段
- 生产环境用 vLLM server 部署文档抽取服务
- 在 Playground/Schema Studio 中构建和验证抽取 schema

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: lift extracts structured JSON from PDFs and images by passing a schema. It's a 9B vision model that returns a JSON 
> L26: - **Two inference modes** - local (HuggingFace) and remote (vLLM server)

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/lift 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 1284 --> 1304
    line [1285, 1286, 1287, 1288, 1292, 1297, 1298, 1300, 1299, 1298, 1300, 1301, 1303, 1303]
```

2026-11-18 1,285 → 2026-12-17 1,303（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0d01a8ad6eee` · [字段定义](../../DATASET.md)*
