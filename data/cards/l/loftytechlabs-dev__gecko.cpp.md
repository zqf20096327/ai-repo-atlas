# loftytechlabs-dev/gecko.cpp

⭐ 3 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/loftytechlabs-dev/gecko.cpp) · [官网](loftytechlabs.com) · 组织维护

**本地 C++20 推理运行时：加载 GGUF 模型生成文本**

由 Lofty Tech Labs 开发的独立 C++20 神经网络推理运行时：通过零拷贝内存映射加载 GGUF 模型，在 CPU SIMD（AVX2+FMA+F16C/NEON）、Apple Accelerate 与 Metal GPU 上执行量化 transformer 层。张量运算、GGUF 解析、BPE 分词、KV 缓存、采样器均为独立实现，声明不依赖 llama.cpp/GGML/Ollama 等外部推理运行时。提供 C ABI、Node-API、Python ctypes、CLI 及 OpenAI 兼容 HTTP/SSE 服务器，并为自家 GeckoQL SQL 工作区提供推理能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部推理运行时依赖，C++20/Obj-C++/Metal 独立实现全套推理组件
- OpenAI 兼容 HTTP/SSE 服务器与 C/Node.js/Python 多语言绑定
- 支持 F32–Q6_K 多种量化格式与 Qwen2/Llama/SmolLM2/Mistral 架构
- 内置 CLI 提供硬件检测、流式推理、基准测试与服务托管

## 适用场景

- 在本地机器上运行 GGUF 量化模型做文本生成
- 通过 OpenAI 兼容接口为本地应用接入模型推理
- 在 Node.js/Python/C++ 项目中嵌入本地推理引擎
- 对 CPU SIMD 与 Metal GPU 推理做可复现基准测量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: **`gecko.cpp`** is a standalone, cross-platform **C++20** neural network inference runtime engineered by **Lofty Te
> L25: `gecko.cpp` powers **GeckoQL** (our local-first AI SQL workspace) and is built as a reusable C++ library with **zer

## 星数曲线

```mermaid
xychart-beta
    title "loftytechlabs-dev/gecko.cpp 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b841ab9377da` · [字段定义](../../DATASET.md)*
