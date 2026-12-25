# sudoingX/qwen4-35b-mtp

⭐ 36 · Shell · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sudoingX/qwen4-35b-mtp) · 个人维护

**在自有硬件上用 llama.cpp 开启 Qwen4 MTP 解码加速的脚本集**

围绕 unsloth 的 Qwen4-35B-A3B GGUF（内置 MTP 头）提供 llama.cpp 服务与测量脚本：serve.sh 按预设启动 llama-server 并在启动前后检查引擎、模型分片与显存，probe.py/depth.py 对比开启与关闭 MTP 的解码速度，并维护跨显卡的配对 A/B 速度表。面向想在自己 GPU 上运行该模型并复现测速的用户，依赖 llama.cpp b12969+ 与 CUDA/Vulkan/ROCm 后端，MTP 默认关闭需用两个旗标开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 llama.cpp 旗标开启 GGUF 内置 MTP 头（--spec-type draft-mtp --spec-draft-n-max）
- serve.sh 启动前校验 llama-server、分片与显存，OOM 时自动下调窗口重试
- probe.py/depth.py 提供配对 A/B 测速，速度表接受社区 PR 补充显卡行
- 提供四种预设（fast/long/max/1m），最多支持 1M 窗口

## 适用场景

- 在自己的 NVIDIA/AMD/Intel/Apple Silicon 显卡上开启 MTP 加速运行 Qwen4-35B-A3B
- 用 probe.py 对比开关 MTP 前后的解码速度并贡献速度表
- 在 128GB 统一内存机器上把 1M 上下文完整放进 GPU 运行

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L5: `serve.sh` starts it with the measured config and checks the engine, the model and the VRAM before and after the sta
> L61: ```bash
> L67: That serves an OpenAI-compatible API at `http://127.0.0.1:8080/v1` (model `qwen4-35b-a3b`) for any chat UI or agent

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/qwen4-35b-mtp 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 26 --> 37
    line [27, 29, 32, 33, 32, 33, 35, 36]
```

2026-12-10 27 → 2026-12-25 36（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0dbf95cebfad` · [字段定义](../../DATASET.md)*
