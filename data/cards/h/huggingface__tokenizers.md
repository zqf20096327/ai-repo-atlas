# huggingface/tokenizers

⭐ 11,396 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/huggingface/tokenizers) · [官网](https://huggingface.co/docs/tokenizers) · 组织维护

**研究/生产场景的多语言分词库，Rust 实现**

Hugging Face 维护的 tokenization 引擎，以 Rust 为参考实现，提供 Python/Node.js/WebAssembly 绑定。v1.0.0 将功能拆为多个子 crate：tk-encode 推理引擎、tk-train 训练（独立 crate，API 未稳定）、tk-serialize 读取 tokenizer.json、tk-convert 升级旧配置、bitcannon 位流预分词。硬件层面无需 SIMD 即可运行正确路径，x86_64 运行时检测指令集，wasm32 需要 simd128 特性。训练功能尚未并入主 crate，需使用 tk-train。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 参考实现，提供 Python/Node.js/WebAssembly 绑定
- 子 crate 拆分：推理、训练、序列化、配置升级各自独立
- bitcannon 位流预分词，零 Unicode 重依赖，提供 gpt2/cl100k/o200k/deepseek 等字节精确语法
- 所有内核带可移植标量回退路径，正确性不依赖 SIMD

## 适用场景

- 为语言模型推理服务加载和执行 tokenizer.json 配置
- 为模型预训练或微调训练分词器（tk-train）
- 在浏览器（WASM）或嵌入式设备上做小体积分词

## 场景标签

 · 领域:NLP/模型基础设施

## 证据(README 行号)

> L7: The SOTA tokenization library on all languages, all models, all hardwares.
> L9: Our goal with `tokenizers` is to develop and maintain the industry's standard tokenization engine, making it the def
> L54: |Rust|✅ reference implementation|

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokenizers 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11229 --> 11493
    line [11251, 11256, 11259, 11263, 11271, 11278, 11289, 11310, 11321, 11327, 11330, 11341, 11357, 11365, 11378, 11399, 11410, 11421, 11437, 11447, 11455, 11449, 11457, 11471, 11394, 11396]
```

2026-11-18 11,251 → 2026-12-17 11,396（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `44e1ef76ff08` · [字段定义](../../DATASET.md)*
