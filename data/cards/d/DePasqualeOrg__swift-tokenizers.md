# DePasqualeOrg/swift-tokenizers

⭐ 10 · Swift · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/DePasqualeOrg/swift-tokenizers) · 组织维护

**为 Swift 开发者封装 Hugging Face Rust tokenizer 的分词库**

基于 Hugging Face Rust tokenizers crate 的 Swift 封装，只负责分词本身、不依赖 Hugging Face Hub。提供从本地目录加载 tokenizer.json、编码/解码、批量编码与带元数据编码（token 字符串、offset 跨度等）、流式 detokenizer、chat template 与 tool calling 消息编码。Rust 后端以 SE-0482 静态库 artifactbundle 分发，消费者添加单个依赖即可；要求 Swift 6.2+，支持 macOS 14+、iOS 17+ 与 Linux（glibc，不支持 musl）。另附与 Swift Transformers 的迁移指南和基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 HF Rust tokenizers crate，经 artifactbundle 提供预编译静态库
- 流式 StreamingDetokenizer 逐 token 输出文本块，缓冲有界
- 支持 chat template 与 tool calling 消息编码
- 附基准测试开关（需 Metal/xcodebuild，仅 benchmark 目标）

## 适用场景

- 在 Swift/iOS/macOS 应用中本地执行 LLM 分词与反分词
- 为自建 Swift 推理管线接入 HF 格式 tokenizer 文件
- 从 swift-transformers 迁移到纯分词、无 Hub 依赖的方案

## 场景标签

 · 领域:LLM 基础设施/分词

## 证据(README 行号)

> L1: Swift Tokenizers is a high-performance Swift wrapper around Hugging Face's Rust `tokenizers` crate. Unlike Swift Tra
> L7: Swift Tokenizers requires Swift 6.2 or newer (Xcode 26 on Apple platforms) and supports macOS 14+, iOS 17+, and Linu

## 星数曲线

```mermaid
xychart-beta
    title "DePasqualeOrg/swift-tokenizers 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f2ad958034de` · [字段定义](../../DATASET.md)*
