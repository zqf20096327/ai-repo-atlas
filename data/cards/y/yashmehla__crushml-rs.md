# yashmehla/crushml-rs

⭐ 11 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yashmehla/crushml-rs) · 个人维护

**给开发者的 Rust 无依赖 ML 模型量化与 safetensors 压缩工具**

用 Rust 编写的模型量化 CLI 与库：对 .safetensors 权重做 FP32→FP16→INT8（per-tensor/per-channel）→打包 INT4 的扫描，并行执行并输出余弦相似度、最大绝对误差、预测翻转与 p50/p95 延迟，附带单二进制本地 Web Studio 查看帕累托前沿。编译为约 2–4 MB 的单一原生二进制，零 Python/C++ 运行时依赖，可作为 Rust crate 调用；PyTorch/ONNX 支持在作者另一 Python 包 crushml 中。路线图含 GGUF、校准、ONNX QDQ 重写与 Python 绑定。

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

- 一次扫描输出 FP32/FP16/INT8/INT4 五种精度变体及压缩率与保真度指标
- 基于 rayon 多核并行量化，输出余弦相似度、预测翻转与 p50/p95 延迟
- 零 Python 依赖，编译为约 2–4 MB 单二进制，内嵌 safetensors 解析器与 HTTP Studio UI
- 同时提供 Rust crate（run_crush）与 CLI/本地 Web Studio 三种使用方式

## 适用场景

- 把 safetensors 模型压缩成 INT8/INT4 以便边缘或浏览器部署
- 对比不同量化精度的体积与延迟/精度权衡后选型
- 在纯 Rust 工程内以库方式批量量化张量

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4: Sweep `FP32` → `FP16` → `INT8` (per-tensor & per-channel) → packed `INT4` in parallel with `rayon`, inspect cosine f
> L23: - **Library + CLI + Local Studio:** Use it directly as a Rust crate (`crushml::run_crush`) or launch the interactiv

## 星数曲线

```mermaid
xychart-beta
    title "yashmehla/crushml-rs 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `82830af90042` · [字段定义](../../DATASET.md)*
