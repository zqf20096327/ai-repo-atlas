# darkautism/rknn-rs

⭐ 22 · Rust · 推送 2026-12-16 · [GitHub](https://github.com/darkautism/rknn-rs) · [官网](https://github.com/darkautism/rknn-rs) · 个人维护

**Rockchip RKNN NPU 的 Rust FFI 绑定库**

将 Rockchip 的 C 语言 rknn_api 封装为安全 Rust 接口，覆盖模型加载（含加密模型与密钥）、推理输入输出读写、矩阵乘法上下文与资源释放。通过 RknnOptions 暴露 rknn_init 的优先级、SRAM、GPU fallback、权重共享等标志；支持 rknnmrt 特性门控。提供线程安全说明：上下文 Send 非 Sync，需用 duplicate 做并行推理；RV1103 上支持零拷贝 bound tensor memory 推理。版本与 RKNN Toolkit 2.5.0 及 librknnrt 对应。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 C rknn_api 为安全 Rust 结构与方法，含资源释放防泄漏机制
- RknnOptions 覆盖 rknn_init 全部标志：优先级、SRAM、GPU fallback、权重共享、解密密钥
- 支持加密模型加载与 RV1103 零拷贝 bound tensor memory 推理
- 线程安全模型：Send 非 Sync，duplicate 支持并行推理

## 适用场景

- 在 Rust 项目中调用 Rockchip NPU 运行 RKNN 模型推理
- 嵌入式设备上做零拷贝推理
- 运行 RKNN Toolkit 加密后的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  * **Rusty API**: Encapsulates the C-based `rknn_api` into safe Rust structs and methods.
> L71: ## RV1103 zero-copy inference

## 星数曲线

```mermaid
xychart-beta
    title "darkautism/rknn-rs 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-18", "2026-12-22"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-23 20 → 2026-12-22 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7c7a5f0ebcb8` · [字段定义](../../DATASET.md)*
