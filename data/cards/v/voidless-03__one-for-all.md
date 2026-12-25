# voidless-03/one-for-all

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/voidless-03/one-for-all) · [官网](https://ofa.ergaton.com) · 组织维护

**面向开发者的零输出token多模态System-One推理引擎**

基于冻结的150M ModernBERT文本核心与可插拔的SigLIP视觉/视频、Whisper音频ONNX编码器，将多模态输入对齐到共享768维嵌入空间，以 output_tokens=0 的方式提供判定、抽取、脱敏、对齐、语义diff、聚类、因果图与嵌入等HTTP端点。支持CPU、浏览器WebGPU/WASM与GPU运行，提供Python SDK、MCP server、TypeScript SDK、Docker部署与托管端点。代码与权重均为Apache-2.0。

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

## 能力要点

- 零自回归解码，CPU上无 transformers 依赖运行推理
- 9类端点：decide/extract/span-ops/align/delta/cluster/graph/embed/pipe
- 浏览器 onnxruntime-web WebGPU/WASM 与 Node 本地引擎
- MCP server（stdio JSON-RPC 2.0）供agent接入

## 适用场景

- 本地或边缘环境对文本/图像/视频/音频做判定与打分
- 文本PII脱敏与提示注入检测
- 多模态语义去重、聚类与匹配
- 为agent提供MCP格式的判定类工具

## 场景标签

`多模态` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: Unified zero-output-token **multimodal System-One engine** covering **Text · Image · Video · Audio** across **CPU**,
> L16: |`POST /v1/decide`|Text, Image, Video, Audio|Calibrated `noul` (yes/no), `choice` (up to 64 options), and `score` (
> L69: ### 3. MCP Server (`ofa-mcp`, stdio JSON-RPC 2.0)

## 星数曲线

```mermaid
xychart-beta
    title "voidless-03/one-for-all 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `69bb0b48590b` · [字段定义](../../DATASET.md)*
