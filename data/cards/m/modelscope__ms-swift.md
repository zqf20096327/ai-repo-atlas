# modelscope/ms-swift

⭐ 16,360 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/modelscope/ms-swift) · [官网](https://modelscope.github.io/ms-swift-space/en/) · 组织维护 · 中文 README

**ModelScope 的 LLM/多模态模型微调训练框架**

ms-swift 是 ModelScope 社区的文本与多模态模型训练框架，覆盖 600+ 纯文本模型与 400+ 多模态模型的 CPT/SFT/偏好对齐/在线 RL 训练。通过 --backend 在 transformers 与 Megatron 后端间切换，CLI 配置 TP/PP/CP/EP 分布式并行；提供 swift.dev Python API 编写自定义训练循环；--mode remote 可连接 twinkle-server 在无本地 GPU 情况下训练。包内同时提供 v4（稳定）与 v5（开发线）两套 CLI，经 USE_SWIFT_V5 环境变量切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 42,235 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 安装:pypi 包 `ms-swift` 月下载 49,651

## 能力要点

- 600+ 纯文本与 400+ 多模态模型的 SFT/DPO/GRPO 训练支持
- transformers 与 Megatron 双后端，CLI 配置 TP/PP/CP/EP/VPP 并行
- 在线 RL（GRPO/PPO/GKD 等）含异步采样与多轮工具调用沙箱
- 支持 GPTQ/AWQ/FP8/BNB 量化导出与 OpenAI 兼容端点部署

## 适用场景

- 对 Qwen、DeepSeek 等开源模型做 LoRA 或全参数微调
- 运行 GRPO/PPO 在线强化学习与蒸馏训练流程
- 无本地 GPU 时连接远程服务器执行训练任务
- 训练后导出量化模型并部署推理服务

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: **ms-swift** is ModelScope's training framework for text-only and multimodal models. It supports **600+ text-only m
> L22: - **Configure distributed training from the CLI.** Select the transformers or Megatron backend with `--backend` and
> L25: - **Run online RL and distillation.** GRPO and its variants (DAPO / GSPO / CISPO / CHORD / DRO), PPO, RFT and GKD s

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-swift 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16131 --> 16380
    line [16151, 16172, 16181, 16187, 16191, 16190, 16199, 16213, 16221, 16236, 16242, 16248, 16263, 16282, 16293, 16299, 16306, 16309, 16323, 16324, 16333, 16339, 16341, 16343, 16348, 16354, 16360]
```

2026-11-25 16,151 → 2026-12-24 16,360（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `412fb534b456` · [字段定义](../../DATASET.md)*
