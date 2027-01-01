# jarojarojaro-jaro/enigma-labz

⭐ 58 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jarojarojaro-jaro/enigma-labz) · 个人维护

**为 RX 7900 XTX 显卡提供本地 LLM 部署配置与实测数据**

Enigma LABZ 发布的单卡（RX 7900 XTX 24GB、Linux、默认频率）本地 LLM 部署配置集：针对 5 个模型（Qwen4 35B、Muse Glimmer 1.5 30B、Mistral 5 Nano 95B、Qwen3.8 27B、Inkling 2 Mini）各给出量化权重、构建步骤、下载脚本、启动器与原始测试数据，指标含代码/散文/30K 长上下文读取的 tok/s、上下文窗口与峰值显存。基于 Citri、Pyroclast、llama.cpp、Project Maya 等推理引擎。脚本与补丁为 MIT 许可，各引擎许可另见文件夹；Mistral 5 Nano 引擎仅限非商业用途。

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

- 单卡 RX 7900 XTX 上 5 个模型的逐项配置（构建/下载/启动器）
- 附代码、散文与 30K 长上下文的吞吐实测数据及峰值 VRAM
- 多推理引擎支持：Citri、Pyroclast、llama.cpp、Project Maya
- Qwen3.8 27B 提供 OrcaRouter 与 Unsloth 两种量化选择

## 适用场景

- 在单张 RX 7900 XTX 上部署并运行本地大模型
- 参考各模型在 AMD 显卡上的吞吐与显存占用数据
- 按代码生成或长上下文阅读需求挑选对应配置

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Our best setup for each model on one stock **RX 7900 XTX · 24 GB · Linux**. No overclock, no power tuning. Each fold
> L29: Custom inference setups by **Enigma LABZ**, built on Citri by Kazuho Oku (Qwen4, Glimmer), Pyroclast by AlienTekOri

## 星数曲线

```mermaid
xychart-beta
    title "jarojarojaro-jaro/enigma-labz 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 62
    line [18, 20, 29, 50, 51, 58]
```

2026-12-25 18 → 2027-01-01 58（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d94cd6e179cf` · [字段定义](../../DATASET.md)*
