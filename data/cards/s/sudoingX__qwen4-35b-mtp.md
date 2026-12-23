# sudoingX/qwen4-35b-mtp

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/sudoingX/qwen4-35b-mtp) · 个人维护

**在自有 GPU 上用 llama.cpp 开启 Qwen4 MTP 解码提速**

面向本地部署者的 llama.cpp 配置与测量脚本集：Qwen4-35B-A3B 的 GGUF 自带 MTP 头，两个 `--spec-type draft-mtp` 相关 flag 即可开启推测解码。仓库提供 serve.sh（启动前检查 VRAM、启动后发真实请求、内存不足时自动下调窗口）、probe.py 与 depth.py 做单卡 A/B 与深度测量，并维护多卡速度表。要求 llama.cpp b12969+，支持 CUDA/Vulkan/ROCm。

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

- 两个 llama.cpp flag 开启 GGUF 内置 MTP 头，实测单聊 1.45-1.71x、深处约 2x 解码
- serve.sh 启动前自检 engine/模型/显存，OOM 时按 4,096 token 步进下调窗口
- probe.py/depth.py 输出 MTP 开关配对 A/B 数据，供向速度表提交各行
- 以 llama-server 提供 OpenAI 兼容 API（127.0.0.1:8080/v1）

## 适用场景

- 在自己 RTX 3090/5090 或 Strix Halo 上本地跑 Qwen4 并加速解码
- 为特定显卡复现或贡献 MTP 基准数据行
- 在 128GB 统一内存机器上把 1M 窗口整个放进 GPU 运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Qwen4-35B-A3B MTP: up to 2x decode in llama.cpp, on your own hardware
> L3: Two llama.cpp flags turn on the multi-token-prediction head that already ships inside unsloth's Qwen4-35B-A3B GGUF. 
> L53: ## Run it

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/qwen4-35b-mtp 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 26 --> 34
    line [27, 29, 32, 33, 32, 33, 33]
```

2026-12-10 27 → 2026-12-23 33（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `745403bbb328` · [字段定义](../../DATASET.md)*
