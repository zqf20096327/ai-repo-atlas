# AlixANNERAUD/nanoglia

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/AlixANNERAUD/nanoglia) · [官网](https://docs.rs/nanoglia) · 个人维护

**在微控制器上运行时加载并执行 .tflite 模型的 no_std Rust 推理引擎**

面向嵌入式开发者的 TinyML 推理库：在运行时从 flash、RAM、SD 卡或网络读取 TensorFlow Lite/LiteRT 模型并直接在微控制器上执行推理，零拷贝加载权重，无需堆分配、RTOS 或厂商 SDK。提供 Rust 与 C/C++ 双 API，内核走 Arm CMSIS-NN、ESP-NN 硬件加速，其余回退纯 Rust 可移植实现；通过自研Arena 分配器按模型预 sizing 内存。支持 Cortex-M、ESP32-S3、RISC-V、WebAssembly 与桌面平台。README 注明 Helium 与 ESP32-S3 SIMD 路径尚无实机验证记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 运行时加载 .tflite 模型，可 OTA 更新模型而无需重烧固件
- CMSIS-NN 与 ESP-NN 硬件加速内核随 crate 发布，无需 ESP-IDF/STM32Cube
- 每次模型与推理上下文各一次分配、推理期间零分配，可用静态缓冲区
- 提供 C API（静态库 + 头文件 + CMake 工程）

## 适用场景

- 在 Cortex-M/ESP32 微控制器固件中嵌入关键词唤醒、图像分类等 TinyML 推理
- 模型以文件形式存储、支持用户侧更换或 OTA 更新模型的设备
- 在浏览器/WebAssembly 环境中运行量化模型
- 无厂商 SDK 依赖的纯 Rust 嵌入式工程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: **Load a `.tflite` neural network at run time and run it on a microcontroller, without a heap,
> L13: an RTOS or a vendor SDK.** `nanoglia` is a `no_std` TinyML inference engine for Rust: it reads
> L31: |Models|TensorFlow Lite / LiteRT `.tflite`, **loaded at run time**: update a model over the air without reflashing 

## 星数曲线

```mermaid
xychart-beta
    title "AlixANNERAUD/nanoglia 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6930f72c72d3` · [字段定义](../../DATASET.md)*
