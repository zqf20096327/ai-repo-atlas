# spy1134/rocm-gfx803

⭐ 12 · LLVM · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/spy1134/rocm-gfx803) · 个人维护

**让 AMD Polaris (gfx803) 老卡运行 ROCm 10.2 与 LLM 的修复镜像栈**

针对 AMD 已从 ROCm 6.0 移除支持的 gfx803 卡（RX 460-590、R9 Fury/Nano），重建 ROCm 10.2、PyTorch 2.15 与 llama.cpp/Ollama 中在该硬件上出错或缓慢的部分，每项修复以 CPU 参考结果校验正确性。以 Docker 镜像形式发布，提供本地语言模型（含 MoE 专家驻留内存）、ComfyUI 图像生成与 SD 1.5 LoRA 训练的启动脚本。限制：需 Linux+Docker、首次构建需数小时与约 100 GB 磁盘、8 GB 显存为主要预算、6.12/6.13 内核有崩溃报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 修复 gfx803 的错误结果与 GPU 挂起问题，全部修复对照 CPU 参考验证
- 提供 Ollama、llama-server、ComfyUI 与自定义 PyTorch 代码四类工作负载镜像
- 针对 Qwen 4 35B-A3B 做 llama.cpp 补丁与调优（MTP drafter、专家驻留显存）
- 含正确性检查工具：test-backend-ops、KL 散度、OpInfo 扫描、SDXL UNet 逐块比对

## 适用场景

- 在 RX 460-590 等 Polaris 卡上运行本地大语言模型
- 老卡上跑 Stable Diffusion 1.5/SDXL 图像生成与 LoRA 训练
- 在 gfx803 上运行自定义 PyTorch 代码

## 场景标签

`图像生成` `微调` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L8: project rebuilds the parts of ROCm 10.2, PyTorch 2.15 and llama.cpp/Ollama that are wrong or slow on gfx8, and
> L10: returns wrong results. Everything ships as Docker images built from this repository.
> L115: - **Linux with Docker** and the buildx plugin, and your user in the `docker` group. Tested on kernel 6.18 LTS;

## 星数曲线

```mermaid
xychart-beta
    title "spy1134/rocm-gfx803 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 11, 12, 12]
```

2026-11-14 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `225e6310eeb7` · [字段定义](../../DATASET.md)*
