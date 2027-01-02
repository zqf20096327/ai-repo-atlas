# Zenon-Chen/Quma

⭐ 12 · C · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Zenon-Chen/Quma) · 个人维护 · 中文 README

**面向桌面核显（UMA）平台的本地 LLM 推理服务引擎**

针对 CPU 或独显优化的通用推理引擎在核显平台上部署困难的情况，本项目为笔记本/小主机的 iGPU（AMD RDNA3/3.5 与 Vega GCN5.1）提供本地 LLM 推理能力：将内存排布与量化策略固化为自定义 .quma 权重格式，配套启动器、OpenAI 兼容服务壳层与裸金属推理内核三层组件，预编译包零 GPU SDK 依赖。支持 DFlash2 树投机解码，通过 /v1/chat/completions 向任意 OpenAI 兼容客户端提供服务。当前主要支持 AMD GFX11xx（Windows 预编译）与 GFX90C（Linux 源码 CLI）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容 API（/v1/chat/completions、/v1/models），默认监听 127.0.0.1:8080
- 预编译发布包零 GPU 计算 SDK 依赖，无需安装 ROCm/oneAPI
- .quma 自定义权重格式与 DFlash2 树投机解码（贪心解码下启用）
- quma.exe probe 检测硬件并自动匹配平台版本；install 支持双镜像断点续传

## 适用场景

- 在没有独显的笔记本或核显小主机上运行本地 LLM 服务
- 在 Cherry Studio/SillyTavern 等客户端中接入本地 OpenAI 兼容端点
- 对 Qwen4-35B-A3B 等模型做核显推理基准测试与调试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  面向桌面端 UMA 架构平台的高性能开箱即用 AI 服务引擎
> L24: - **三层解耦的开箱即用架构**：零外部依赖的启动器（`quma.exe`）、完整 OpenAI 兼容服务壳层（`quma-server.exe`）与纯裸金属推理引擎（`quma_engine.dll`）彻底解耦，零外部 GPU
> L81: **Cherry Studio · Open WebUI · SillyTavern · Cursor · Cline · OpenCode · Python OpenAI SDK**，以及任何支持标准 OpenAI API（`/

## 星数曲线

```mermaid
xychart-beta
    title "Zenon-Chen/Quma 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 8, 10, 10]
```

2026-12-30 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3a752e849a35` · [字段定义](../../DATASET.md)*
