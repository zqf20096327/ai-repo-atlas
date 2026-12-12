# flachesis/gemini-rust

⭐ 80 · Rust · MIT · 推送 2026-11-27 · [GitHub](https://github.com/flachesis/gemini-rust) · [官网](https://crates.io/crates/gemini-rust) · 个人维护

**面向 Rust 开发者的 Google Gemini API 客户端库**

封装 Google Gemini API 的 Rust 客户端库，发布于 Crates.io，MIT 许可。提供 Interactions API 统一接口（服务端状态管理、后台执行、SSE 流式、Managed Agents）与旧版 generateContent 接口（已声明 deprecated），README 含完整迁移指南与新旧接口对照。功能覆盖函数调用、Google Maps Grounding、批量处理、内容缓存、文本生成、图像生成、语音合成、嵌入、文件搜索 RAG、安全设置等，基于 tokio 异步运行时并内置 tracing 可观测性。面向需要在 Rust 应用中接入 Gemini 模型的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Interactions API：服务端多轮状态、后台执行与轮询/webhook 回调
- 支持函数调用、Google Search、Google Maps Grounding 与 OpenAPI schema
- 多模态：文本生成图像、多说话人语音合成、图像/视频处理
- 文件搜索 RAG：自动分块、嵌入索引与来源引用

## 适用场景

- 在 Rust 服务中接入 Gemini 做文本生成与流式输出
- 为文档构建语义检索问答（File Search RAG）
- 批量生成内容并缓存系统指令以控制成本
- 构建带 Google Maps 定位信息的地理感知应用

## 场景标签

`RAG` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: A comprehensive Rust client library for Google's Gemini API.
> L14: - **🚀 Complete Gemini API Implementation** - Full support for all Gemini API endpoints

## 星数曲线

```mermaid
xychart-beta
    title "flachesis/gemini-rust 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 78 --> 81
    line [79, 80, 80]
```

2026-11-13 79 → 2026-12-12 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `668aa9f38cc4` · [字段定义](../../DATASET.md)*
