# BBuf/RWKV-World-HF-Tokenizer

⭐ 34 · Python · 推送 2026-12-12 · [GitHub](https://github.com/BBuf/RWKV-World-HF-Tokenizer) · 个人维护

**RWKV World 词表的 Hugging Face tokenizer 适配与转换示例库**

将 RWKV World 词表适配到 Hugging Face tokenizer 接口，保留 BlinkDL RWKV World 模型的 checkpoint 转换脚本、模型封装与 CPU/GPU 推理示例。内置离线可用的 Python tokenizer 与词表文件，附带单元测试校验全部 ID 往返、特殊 token 与本地保存重载；文档记录字节级编码行为表与 486 个非 UTF-8 片段的处理方式，并提供 RWKV5 3B checkpoint 转 HF 格式的脚本及 RWKV4 169M 的 LAMBADA 对比结果。仓库自述为参考档案维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RWKV World 词表适配 Hugging Face AutoTokenizer 接口，ID 1–65,529 与原 Python trie 一致
- 保留 checkpoint 转换脚本与 CPU/GPU 推理示例
- 离线单元测试覆盖全 ID 往返、批量输入与 save/reload
- 字节级编码行为文档与非 UTF-8 片段的 byte literal 展示

## 适用场景

- 在 Transformers 4.40.2 中加载 RWKV World tokenizer 做本地编码
- 把 RWKV5 World checkpoint 转换为 Hugging Face 格式并生成
- 对比原始 Python tokenizer 与 HF 适配器的编码结果

## 场景标签

 · 领域:LLM 基础设施/模型工具

## 证据(README 行号)

> L3: This repository adapts the RWKV World vocabulary to the Hugging Face tokenizer interface. It also preserves checkpoi
> L53: 1. The RWKV5 conversion script downloads a specific 3B checkpoint from BlinkDL/rwkv-5-world, runs the Python conver

## 星数曲线

```mermaid
xychart-beta
    title "BBuf/RWKV-World-HF-Tokenizer 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-24"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-10 34 → 2026-12-24 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ddd8c68930c4` · [字段定义](../../DATASET.md)*
