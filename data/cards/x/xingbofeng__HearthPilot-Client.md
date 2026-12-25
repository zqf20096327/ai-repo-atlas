# xingbofeng/HearthPilot-Client

⭐ 73 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/xingbofeng/HearthPilot-Client) · 个人维护 · 中文 README

**炉石开源神经搜索引擎的模型训练与评测桌面客户端**

围绕上游开源项目 HearthPilot 构建的第三方训练与评测客户端，覆盖训练数据采集、离线自博弈训练、同种子配对评测与端到端实测验证四环节。支持基于 FasterStone 离线模拟器的自博弈训练（ExIt/Gumbel）、同随机种子镜像对弈并输出胜率变化与 McNemar 检验、.pt2 便携模型导出，以及多数据源加权的竞技场选牌评分引擎。提供 Windows/macOS 预编译安装包，也可从源码构建。作者声明严禁商业用途与违规线上使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同种子镜像配对评测：输出胜率净变化、McNemar p 值与学习曲线
- PyTorch torch.export 导出零源码 .pt2 便携推理包
- 支持 Apple Silicon Metal MPS 与 NVIDIA CUDA 训练加速
- MIT 开放策略协议允许以纯 Python 规则/树搜索/LLM HTTP 接口接入评测

## 适用场景

- 对 HearthPilot 不同权重版本做同种子配对胜率评测
- 采集对局轨迹用于模仿学习/行为克隆训练数据
- 在离线模拟器中基准测试自编策略与外部策略
- 研究竞技场多数据源加权选牌评分算法

## 场景标签

`模型训练` `模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3:  基于上游 HearthPilot 构建的第三方非官方模型训练与评测客户端 —— 面向 PyTorch 强化学习评测、训练数据采集与 Electron 架构交流
> L20: > 1. **纯技术学习与模型评测定位**：本项目定位为上游开源神经搜索引擎 `HearthPilot` 的**第三方开源模型训练与评测客户端（Evaluation & Training Client）**，由作者纯粹出于学习 *
> L31: **HearthPilot-Client**（简称 `HPC`）是围绕上游开源项目 **`HearthPilot`** 构建的**第三方非官方模型训练与评测客户端（Evaluation & Training Client）**（独
> L40: - **MIT 开放策略评测协议（`hpc-protocol`）**：面向不熟悉 PyTorch 或 `.NET` 的算法学习者，提供轻量级模板仓 `packages/hpc-strategy-template`（MIT 协议）。

## 星数曲线

```mermaid
xychart-beta
    title "xingbofeng/HearthPilot-Client 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 69 --> 74
    line [70, 73]
```

2026-12-24 70 → 2026-12-25 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2a481d72aacf` · [字段定义](../../DATASET.md)*
