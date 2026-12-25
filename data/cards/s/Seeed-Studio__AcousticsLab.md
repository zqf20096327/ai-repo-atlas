# Seeed-Studio/AcousticsLab

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Seeed-Studio/AcousticsLab) · [官网](https://seeed-studio.github.io/AcousticsLab/) · 组织维护

**嵌入式 Linux 上的本地声学 AI 工具包：声音事件检测的开发与部署**

以 Rust 单二进制守护进程 acousticslabd 为核心的声学分析平台，负责实时音频通路与混合 NPU/CPU 推理管线，配套浏览器 Web 控制台用于数据集管理、模型微调与部署；通过 WebSocket、Unix socket 与 HTTP/JSON+SSE 控制面集成。面向需要在嵌入式 Linux（SBC）上做声音事件检测的开发者。提供 deb/rpm 安装包与 systemd 启动方式，也可从源码构建（需 Rust 1.94+、protoc、cmake）。README 给出 RV1126B 上 1 秒数据约 4.9 ms 的延迟与约 18 MB RSS 的内存占用数据。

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

- 单二进制守护进程内置混合 NPU/CPU 推理管线，支持自动 CPU 回退
- 浏览器 Web 控制台完成数据集管理、端上微调与直接部署
- 通过 WebSocket、Unix socket、HTTP/JSON+SSE 控制面集成
- 零依赖单二进制打包，支持模型热替换与跨架构权重迁移

## 适用场景

- 在嵌入式 Linux 板卡上部署实时声音事件检测
- 在设备端用少量样本微调声学模型
- 对音频与数据集保留在本机的本地化声学分析

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A private, multi-backend, fully-local AI/ML toolkit for the seamless development and deployment of real-time sound 
> L12: The next generation of AcousticsLab, powered by a self-contained Rust backend with hybrid NPU/CPU inference engine 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1e4d5f2af9e7` · [字段定义](../../DATASET.md)*
