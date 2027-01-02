# google/magika

⭐ 19,161 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/google/magika) · [官网](https://securityresearch.google/magika/) · 组织维护

**给开发者/安全场景用的 AI 文件类型检测工具**

Magika 是一个基于深度学习的文件内容类型检测工具，底层使用数 MB 大小的自研优化模型，可在单 CPU 上毫秒级完成识别。模型在约 1 亿样本、200+ 内容类型上训练评估。提供 Rust 编写的 CLI、Python API，以及 Rust、JavaScript/TypeScript、Go 绑定。2.0 候选版改用纯 Rust tract 运行时去除 ONNX Runtime 外部依赖，支持 YARA 自定义规则与原生格式解析器，支持 Metal/CUDA GPU 加速与并行批处理。注意：项目声明为非官方 Google 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.8 天,年发版 6,51 位贡献者
- 涨星:近 1 天 **+0**(自 20261016 起算)
- 安装:pypi 包 `magika` 月下载 15,571,408
- 平台:MACOS / LINUX · 协议:—

## 能力要点

- 单 CPU 推理约 5ms/文件，推理时间与文件大小近乎无关
- 约 1 亿样本、200+ 内容类型训练，测试集平均约 99% 精度/召回
- CLI、Python、JavaScript/TypeScript、Go 多语言接口
- 按内容类型的阈值系统与 high-confidence/medium-confidence/best-guess 预测模式

## 适用场景

- 在 Gmail/Drive 类场景中识别上传文件的真实类型以路由安全扫描
- 批量递归扫描目录并对数千个文件做内容类型识别
- 在 Python/JS 服务中集成文件类型判断逻辑

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: Magika is a novel AI-powered file type detection tool that relies on the recent advance of deep learning to provide
> L44: - Available as a command line tool written in Rust, a Python API, and additional bindings for Rust, JavaScript/Type

## 星数曲线

```mermaid
xychart-beta
    title "google/magika 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18875 --> 19188
    line [18901, 18903, 18904, 18907, 18909, 18916, 18919, 18916, 18918, 18927, 18928, 18930, 18932, 18935, 18939, 18941, 18945, 18946, 18949, 19097, 19111, 19141, 19161, 19159, 19162, 19162]
```

2026-12-04 18,901 → 2027-01-02 19,162（+261）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c71dd7edd034` · [字段定义](../../DATASET.md)*
