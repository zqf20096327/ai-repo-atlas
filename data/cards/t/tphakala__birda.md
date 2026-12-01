# tphakala/birda

⭐ 43 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/tphakala/birda) · 个人维护

**面向生物声学研究的 CLI 鸟类声音检测工具**

用 Rust 编写的跨平台命令行工具，通过 ONNX Runtime 运行 BirdNET、Google Perch、BSG、BattyBirdNET 等模型，对音频文件执行物种检测与分类，输出 CSV、Parquet、Raven、Kaleidoscope 等格式供声学研究工作流使用。内置模型注册表可按区域安装模型，支持经纬度动态物种范围过滤、批量处理、片段提取，以及 CUDA/TensorRT/OpenVINO 等 GPU 执行提供者。预编译二进制发布于 Releases，也可用 Rust 1.92+ 从源码构建；另提供配套的 Electron 桌面 GUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 5 类模型：BirdNET v2.4、BirdNET+（44 区域）、Perch v2（44 校准区域）、BSG、BattyBirdNET（11 区域）
- BirdNET Geomodel 动态物种范围过滤（12,012 物种）或静态物种列表
- CUDA/TensorRT/OpenVINO GPU 加速与批量处理、断点续跑
- 输出 CSV/Parquet/Raven/Audacity/Kaleidoscope/JSON，支持 NDJSON 流式模式

## 适用场景

- 批量分析录音目录，生成鸟类物种检测结果表
- 用 Raven 或 Kaleidoscope 格式对接声学研究分析流程
- 按经纬度过滤当地可能出现的物种以降低误检
- 从检测结果中提取按物种归类的音频片段

## 场景标签

 · 领域:生态/生物声学工具

## 证据(README 行号)

> L8: A fast, cross-platform CLI tool for bird and wildlife sound detection using BirdNET, Google Perch, BSG, and BattyBir
> L12: - **Multiple AI Models**: BirdNET v2.4, BirdNET+ V3.0 (global + 44 regional models), Google Perch v2 (global + 44 c

## 星数曲线

```mermaid
xychart-beta
    title "tphakala/birda 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 41, 43, 43]
```

2026-10-29 41 → 2026-12-01 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e480cb84af3b` · [字段定义](../../DATASET.md)*
