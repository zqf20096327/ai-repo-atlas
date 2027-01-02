# heerte869-droid/qwen4-mlx-qat

⭐ 8 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/heerte869-droid/qwen4-mlx-qat) · [官网](https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX) · 个人维护

**面向 Mac 用户的 Qwen4-35B-A3B MLX 量化审计与启动工具包**

针对 Apple Silicon 上 Qwen4-35B-A3B 的 MLX 量化工具集：提供 native-BF16 Pure-KL QAT 配方（JSON 配置与参考实现）、通过 HTTP Range 请求只读 Safetensors 头的零下载审计器 qwen4-mlx-audit（检查 F16/BF16 scale 计数、逐位宽参数分布与常驻内存占用），以及按统一内存自动选择 Splash+DFlash2 运行配置的启动脚本和基准测试脚本。附带 5.2-bit QAT 权重发布于 HuggingFace，需 32GB+ 统一内存 Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- qwen4-mlx-audit 仅读取 JSON 头（约 200 KB）即可审计任意 HuggingFace MLX 仓库
- qwen4-mlx-launch 通过 sysctl 读取统一内存并自动选择 32/48/64GB+ 档位配置
- Pure-KL native-BF16 QAT 配方含 STE 量化器、Top-K Forward KL 损失与模块分级路由器
- 提供 TTFT/解码速度/确定性检查的本地基准脚本

## 适用场景

- 在 Mac 上部署 Qwen4-35B-A3B 前审计各 MLX 量化仓库的精度结构与内存占用
- 按本机内存档位一键配置 Splash+DFlash2 本地推理服务
- 复现或改编 Qwen4 混合精度 QAT 配方

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Zero-Drift Native-BF16 Pure-KL QAT Recipe, Zero-Download MLX Safetensors Auditor, and Auto-Tuned Apple Silicon (`S
> L56: `qwen4-mlx-audit` reads **only the Safetensors JSON headers via HTTP Range requests** (~200 KB total) on **any** Hu
> L116: ## 3. One-Command Auto-Tuned Apple Silicon Launcher

## 星数曲线

```mermaid
xychart-beta
    title "heerte869-droid/qwen4-mlx-qat 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 7, 8, 8]
```

2026-12-21 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `dccf34d0c47d` · [字段定义](../../DATASET.md)*
