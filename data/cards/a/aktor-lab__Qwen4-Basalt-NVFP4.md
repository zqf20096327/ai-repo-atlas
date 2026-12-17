# aktor-lab/Qwen4-Basalt-NVFP4

⭐ 76 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) · [官网](https://aktorlab.com) · 个人维护

**在 Blackwell GPU 上用 Basalt 量化部署 Qwen4-35B-A3B 的验证配方集**

为 Basalt 推理引擎提供 Qwen4-35B-A3B NVFP4 的服务化部署配方与配置：覆盖 16 GB 消费级显卡到 DGX Spark 等多档 Blackwell 硬件，按 GPU 分层给出固定引擎分支提交、启动脚本 tier 参数与基准数据（tok/s、bit-exact 一致性计数）。提供 install.sh 一键构建（含下载约 46 GB 权重包）、start.sh 分层启动命令，以及可直接粘贴给编码 Agent 的故障安全安装提示词。要求 CUDA Toolkit 13.0+，仅支持 sm_120/sm_121，不支持 Ampere/Ada/Hopper。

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

- 按硬件分层（16GB/32GB/PRO/96GB/DGX Spark/多卡）提供经 parity 验证的部署配方
- git clone + install.sh 一键构建引擎并下载约 46 GB 权重包
- 提供可直接粘贴给 Claude Code/Cursor 等编码 Agent 的安装提示词
- 附带各 tier 的 HTTP 实测 tok/s 与 bit-exact 验证计数数据

## 适用场景

- 在 RTX 50 系/PRO 系显卡上本地部署 Qwen4-35B-A3B NVFP4
- 在 DGX Spark 统一内存设备上运行本地大模型服务
- 让编码 Agent 自动完成 GPU 检测、引擎构建与服务启动

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: Reproducible, bit-exact greedy parity-verified recipes for serving **Qwen4-35B-A3B NVFP4** on **Basalt** across NVID
> L26: > **Requirement:** Basalt is built specifically for **NVIDIA Blackwell (`sm_120` / `sm_121`) + CUDA Toolkit 13.0+**
> L33: ./tools/start.sh --tier <tier> --basalt-bin ./basalt/bin/basalt --model ./weights/Qwen4-35B-A3B-NVFP4.basalt   # se

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-Basalt-NVFP4 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30 --> 80
    line [34, 45, 48, 55, 60, 66, 71, 74, 76, 76]
```

2026-12-06 34 → 2026-12-17 76（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bdcffd8c2131` · [字段定义](../../DATASET.md)*
