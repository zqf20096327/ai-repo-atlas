# jarojarojaro-jaro/enigma-labz

⭐ 58 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jarojarojaro-jaro/enigma-labz) · 个人维护

**单张 RX 7900 XTX 上多个本地 LLM 的实测配置合集**

面向在 AMD Radeon RX 7900 XTX（24 GB、Linux）上本地运行 LLM 的用户，按模型给出经过测速的完整配置：每个文件夹包含构建方式、权重下载、启动脚本与原始测量数据。覆盖 Qwen4 35B、Muse Glimmer 1.5 30B、Qwen3.8 27B、Inkling 2 Mini 等，附代码/长文本/长上下文读取的 tok/s 与峰值显存表，标注无超频、单用户、T=0 等测量条件。部分大模型依赖把专家权重放进 64 GB 系统内存的引擎，且该引擎仅限非商业使用。脚本与补丁为 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模型提供构建、权重下载、启动器与原始测量的完整文件夹
- 单卡无超频条件下给出 tok/s、上下文窗口与峰值显存实测表
- 基于 Citri、Pyroclast、llama.cpp、Project Maya、cpm5 等多种推理引擎
- 含 8/12/16 GB NVIDIA 卡的 MiniCPM5 15B 配置

## 适用场景

- 在 RX 7900 XTX 上按实测速度选择并搭建本地 LLM
- 查找各模型在此显卡上的权重下载与启动脚本
- 参考长上下文（50 万 token 级）配置方案

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Enigma LABZ: fast local LLM setups for the Radeon RX 7900 XTX
> L3: Our best setup for each model on one stock **RX 7900 XTX · 24 GB · Linux**. No overclock, no power tuning. Each fold
> L35: Custom inference setups by **Enigma LABZ**, built on Citri by Kazuho Oku (Qwen4, Glimmer), Pyroclast by AlienTekOri

## 星数曲线

```mermaid
xychart-beta
    title "jarojarojaro-jaro/enigma-labz 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 62
    line [18, 20, 29, 50, 51, 58, 58]
```

2026-12-25 18 → 2027-01-02 58（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `aca94b4f76b5` · [字段定义](../../DATASET.md)*
