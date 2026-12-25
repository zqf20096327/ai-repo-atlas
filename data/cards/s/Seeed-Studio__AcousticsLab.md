# Seeed-Studio/AcousticsLab

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Seeed-Studio/AcousticsLab) · [官网](https://seeed-studio.github.io/AcousticsLab/) · 组织维护

**面向嵌入式 Linux 的全本地实时声音事件检测平台**

以 Rust 编写的单二进制后端 acousticslabd 为核心，运行混合 NPU/CPU 推理管线，处理实时音频并输出声音事件检测结果；配套浏览器 Web 控制台用于管理数据集、微调模型和部署。全本地运行、无遥测，支持模型热替换与零停机部署，通过 WebSocket、Unix socket 与 HTTP/JSON+SSE 控制面集成到外部系统。提供 .deb/.rpm 安装包（arm64/amd64），也可从源码构建，需 Rust、protoc 与 cmake。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合 NPU/CPU 推理管线，CPU 自动回退，适配各类 Linux SBC
- 设备上微调仅需 0.1GB 内存（约 1 万样本），推理约 18MB RSS
- 单二进制免依赖部署，Web 控制台管理数据集、微调与部署
- 支持模型热替换零停机及多架构权重导出/导入

## 适用场景

- 在嵌入式 Linux 设备上部署实时声音/振动异常检测
- 不依赖云服务的本地化音频数据分析与模型微调
- 跨不同 NPU 能力的设备分布式部署同一模型

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  A private, multi-backend, fully-local AI/ML toolkit for the seamless development and deployment of real-time sound 
> L12: The next generation of AcousticsLab, powered by a self-contained Rust backend with hybrid NPU/CPU inference engine 
> L53: The `acousticslabd` is a single binary that owns the real-time audio path, hybrid CPU/NPU pipeline and exposes the 

## 星数曲线

```mermaid
xychart-beta
    title "Seeed-Studio/AcousticsLab 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2b50af083f01` · [字段定义](../../DATASET.md)*
