# jarojarojaro-jaro/enigma-labz

⭐ 65 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jarojarojaro-jaro/enigma-labz) · 个人维护

**在单张 RX 7900 XTX 上快速运行本地 LLM 的配置与实测集**

针对一张未超频的 AMD RX 7900 XTX（24 GB，Linux）整理的多套本地 LLM 运行配置：每个模型目录内含构建产物、权重下载步骤、启动器与原始测量数据。README 提供代码/散文生成、长 prompt 读取的 tok/s 表格、上下文长度与峰值显存，并注明测量日期、次数与采样设置。部分配置依赖 CPU 卸载（需 64 GB 内存）且引擎仅限非商业使用；脚本与补丁为 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个模型的吞吐、上下文窗口与峰值显存实测表
- 每个配置目录含构建、权重下载、启动器与原始数据
- 覆盖 3_XXS 至 Q4_K 等多种量化与 CPU 卸载方案
- 基于 Citri、Pyroclast、llama.cpp、Project Maya 等多个推理引擎

## 适用场景

- 为单张 RX 7900 XTX 选择合适的本地模型与量化配置
- 复现或对照 Linux 上 AMD GPU 的 LLM 吞吐数据
- 按代码/长文阅读等用途挑选对应配置

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Our best setup for each model on one stock **RX 7900 XTX · 24 GB · Linux**. No overclock, no power tuning. Each fold
> L37: Custom inference setups by **Enigma LABZ**, built on Citri by Kazuho Oku (Qwen4, Glimmer), Pyroclast by AlienTekOri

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `955b2c6a787c` · [字段定义](../../DATASET.md)*
