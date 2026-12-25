# youmeishiStore/blackwell-rtx50-p2p-unlock

⭐ 3 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/youmeishiStore/blackwell-rtx50-p2p-unlock) · 个人维护 · 中文 README

**解锁 RTX 50 系异构双卡 GPU P2P 的驱动补丁与一键脚本**

记录在 Ubuntu 上用 nvdriver（Rust 实现的内核模块 nvidia_rs.ko）替换官方 NVIDIA 内核驱动，点亮 RTX 5070 Ti + RTX 5060 异构双卡，并通过补丁版 libcuda 打通跨芯片 PCIe P2P 的完整流程。提供一键脚本：8 道环境检测、按当前内核编译驱动、可选打 P2P 补丁并验证。附官方驱动与解锁后的 llama.cpp 张量并行、basalt 专家分放双卡推理基准数据，并给出 TP 收益的适用条件分析。仅适用 Debian/Ubuntu + x86_64 + headless 卡，无 DKMS，内核升级后需重跑脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键脚本自动检测环境、编译 nvdriver 内核模块、可选打 P2P 补丁并验证
- RTX 5070 Ti（GB203）+ RTX 5060（GB205）异构跨芯片 P2P 实装记录
- 补丁版 libcuda 绕过 stock libcuda 的跨架构 peer access 拒绝
- 含 llama.cpp TP 与 basalt 双卡推理的对照基准数据

## 适用场景

- 让消费级 GeForce 双卡在 Linux 下互通 P2P 以跑多卡 LLM 推理
- 用一张主卡加多张异构副卡扩显存跑大模型
- 评估张量并行在多卡拓扑下是否值得开启

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L110: 一句话：**适合张量并行（vLLM/SGLang/llama.cpp TP）的场景：多显卡、多用户、多并发请求，模型全在显卡里（不卸载到内存，或只少量卸载）——这种场景 P2P 必有用，且卡越多越值**；basalt/strat
> L120: 5. **框架/算子要支持**：真 TP = vLLM `--tp` / SGLang / TensorRT-LLM（NCCL）；llama.cpp `-sm tensor` 是实验性（要 `-fa on`、KV 非量化、den
> L134: 2. **basalt/strata 式专家存放**：一张主卡 + 不限张数副卡，副卡各拿一批专家**就地计算**，把计算结果（不是专家权重）拷回主卡、由主卡聚合后生成 token。这条路不需要逐层 all-reduce，对卡数

## 星数曲线

```mermaid
xychart-beta
    title "youmeishiStore/blackwell-rtx50-p2p-unlock 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `75f043ae85d2` · [字段定义](../../DATASET.md)*
