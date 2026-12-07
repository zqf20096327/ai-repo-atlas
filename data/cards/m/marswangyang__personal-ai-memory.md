# marswangyang/personal-ai-memory

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/marswangyang/personal-ai-memory) · [官网](https://ai-memory-beta.vercel.app/) · 个人维护 · 中文 README

**本地保存 ChatGPT/Claude 等 AI 对话并支持语义检索的 Chrome 扩展**

本地优先的 Chrome MV3 扩展：后台静默捕获用户在 ChatGPT、Claude、Gemini、Perplexity、Grok 上的对话，存入浏览器 IndexedDB 并构建本地语义索引；检索采用向量（ONNX 嵌入+时间衰减）与 BM25 的 RRF 融合，并提供一键 Recall 把相关记忆注入新对话。数据不出设备、无需账号与 API key，仅首run需下载 ONNX 模型。v0.0.8 为最终版本，项目已停止维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 被动捕获 5 个 AI 平台对话，存入本地 IndexedDB
- 向量+BM25 混合检索（RRF 融合），嵌入经 Transformers.js/ONNX 本地计算
- 一键 Recall 将相关记忆注入新对话
- 支持 JSON 全量备份导出/导入与 8 种 UI 语言

## 适用场景

- 把与 ChatGPT/Claude 的历史对话留在本地并随时语义搜索
- 在新对话中一键召回过往相关上下文
- 不想用云服务或 API key 时本地管理 AI 对话记录

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L28: > A Chrome extension that **silently captures** your ChatGPT / Claude / Gemini / Perplexity / Grok conversations an
> L78: |**Hybrid search**|Vector (time-decay) + BM25, fused with RRF for best-of-both results|
> L158: |Where is data stored?|**Browser-local IndexedDB only** (`AIMemoryDB`) — never leaves your device|

## 星数曲线

```mermaid
xychart-beta
    title "marswangyang/personal-ai-memory 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-07"]
    y-axis "stars" 68 --> 74
    line [69, 71, 70, 71, 72, 73, 73]
```

2026-11-07 69 → 2026-12-07 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `e3c129fde64a` · [字段定义](../../DATASET.md)*
