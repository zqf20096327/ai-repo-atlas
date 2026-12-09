# aktor-lab/Qwen4-Basalt-NVFP4

⭐ 48 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) · 个人维护

**为 Basalt 引擎提供 Qwen4-35B-A3B NVFP4 量化推理的验证配方与配置**

面向 NVIDIA Blackwell GPU（sm_120/sm_121）的 Qwen4-35B-A3B NVFP4 服务化配方仓库：提供按显存分层（16GB/32GB/PRO/96GB/DGX Spark/多卡）的启动脚本、固定引擎分支与 SHA-256 校验的权重包下载流程，并附贪婪解码位级一致（bit-exact）验证与吞吐测试回执。以 git clone + install.sh 构建方式运行，要求 CUDA Toolkit 13.0+ 与源码编译 Basalt 引擎；不支持 Pre-Blackwell 架构。另提供可粘贴给编码代理的一键安装提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 GPU 分层的 tools/start.sh 启动配方（16gb/32gb-5090/96gb/spark 等 tier）
- bit-exact 贪婪解码一致性验证与速度回执（receipt）
- 46 GB 权重包 SHA-256 校验下载与已有包复用（零重复下载）
- 支持 DFlash2 投机解码与内置 MTP 两种路径

## 适用场景

- 在 RTX 5090/5060 Ti 等 Blackwell 消费卡上本地部署 Qwen4-35B-A3B NVFP4
- 在 DGX Spark GB10 上以统一内存运行该模型并复现测速
- 按固定 pin 的分支与配置做可复现的推理性能测试

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Reproducible, bit-exact greedy parity-verified recipes for serving **Qwen4-35B-A3B NVFP4** on **Basalt** across NVID
> L25: > **Requirement:** Basalt is built specifically for **NVIDIA Blackwell (`sm_120` / `sm_121`) + CUDA Toolkit 13.0+**
> L31: ./scripts/install.sh --download-weights     # builds the pinned engine, creates basalt/.venv, downloads the ~46 GB 

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-Basalt-NVFP4 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 33 --> 49
    line [34, 45, 48]
```

2026-12-06 34 → 2026-12-09 48（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `76d6c4c65a31` · [字段定义](../../DATASET.md)*
