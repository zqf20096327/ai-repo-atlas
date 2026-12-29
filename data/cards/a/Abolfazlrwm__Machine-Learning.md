# Abolfazlrwm/Machine-Learning

⭐ 18 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Abolfazlrwm/Machine-Learning) · [官网](https://abolfazlrwm.github.io/Machine-Learning/) · 个人维护

**机器学习作品集：从零实现 TinyGPT、波斯语 RAG 与 FastAPI 服务**

多个端到端机器学习项目合集，覆盖 scikit-learn 流水线到 LLM 检索：旗艦项目用纯 NumPy 实现反向模式 autograd 引擎、decoder-only transformer 与 Adam；波斯语 RAG 项目融合 E5 嵌入 + FAISS 与从零实现的 BM25（RRF 融合），含双语查询扩展、答案缓存、prompt-injection 防护与 RAGAS 风格评测；另有 AI 文本检测、推荐系统、股票信号、垃圾短信分类项目，统一由 FastAPI 层暴露 HTTP API 与 SSE 流式输出。每个项目带 src/ + tests/、评测数字与方法论文档，提供浏览器内运行的两个在线演示（Pyodide/WASM 与 Transformers.js）及 Hugging Face Spaces 部署；HF Docker/Gradio Spaces 免费档现要求 PRO 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 NumPy 从零实现 autograd 引擎 + decoder-only transformer（249k 参数，CPU 65 秒训练），每个原语经数值梯度校验
- 波斯语 RAG：E5+FAISS 与从零 BM25 经 RRF 融合，含重排、双语 prompt-injection 防护、Prometheus 指标与 RAGAS 风格评测
- 一个 FastAPI 层服务 RAG/短信分类/股票三组模型，支持 SSE 流式、限流与降级健康检查
- 两个完全在浏览器内运行的在线演示（Pyodide/WASM 与 Transformers.js ONNX），无服务端推理

## 适用场景

- 学习从零实现反向传播与 transformer 内部机制
- 参考波斯语（低资源语言）RAG 的混合检索与评测方案
- 以 FastAPI + Docker 部署多模型推理 API
- 查看含 walk-forward 验证与无泄漏回测的金融 ML 实践

## 场景标签

`RAG` `模型评测` `金融量化` `推荐系统` · 领域:评测与运维

## 证据(README 行号)

> L5: A collection of end-to-end machine learning projects — from classical
> L47: > **Flagship: `tiny-gpt-from-scratch`** — a tape-based
> L61: |`rag-farsi-assistant`|LLM / Retrieval (RAG)|Persian RAG: E5 embeddings + FAISS **fused with a from-scratch BM25 vi

## 星数曲线

```mermaid
xychart-beta
    title "Abolfazlrwm/Machine-Learning 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-29"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 18, 18]
```

2026-11-30 14 → 2026-12-29 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bafe2da8887f` · [字段定义](../../DATASET.md)*
