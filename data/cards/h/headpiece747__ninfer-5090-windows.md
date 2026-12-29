# headpiece747/ninfer-5090-windows

⭐ 95 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/headpiece747/ninfer-5090-windows) · 个人维护

**RTX 5090 专用的 Windows 原生 LLM 推理引擎移植**

NInfer 引擎的 Windows 原生移植，用 MSVC + CUDA 13.3 在 Windows 11 x64 编译，不依赖 WSL2 或 Docker。面向单张 RTX 5090（sm_120a）运行 Qwen3.8-27B 的五个 v3 工件（nvfp4 量化），提供 8 个启动器，全部支持视觉输入与 262,144 token 上下文，配备 DFlash2 / MTP 投机解码。通过本地 CLI 或兼容 OpenAI/Anthropic 的 HTTP API 提供文本、图像、视频推理；发布包附 SHA-256 校验、模型下载与本地权重转换脚本，另有前缀 KV 复用与内存预留机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡 RTX 5090 上的 NVFP4 量化推理，262,144 token 上下文
- DFlash2 / MTP 投机解码，8 个预配置启动器
- 兼容 OpenAI/Anthropic 的本地 HTTP API 与 CLI
- 可复用前缀 KV 检查点与资源感知调度

## 适用场景

- 在 Windows 上无 WSL2/Docker 地本地运行 Qwen3.8-27B 视觉模型
- 单卡长上下文对话与多模态推理服务
- 对比不同量化工件与投机解码路线的吞吐

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: Docker. It runs text, image, and video prompts through a local CLI or OpenAI-/Anthropic-compatible
> L92: - Windows 11 x64 and an NVIDIA GeForce RTX 5090 (`sm_120a`);

## 星数曲线

```mermaid
xychart-beta
    title "headpiece747/ninfer-5090-windows 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-29"]
    y-axis "stars" 94 --> 97
    line [96, 95, 96, 95, 95]
```

2026-11-30 96 → 2026-12-29 95（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d5119f169680` · [字段定义](../../DATASET.md)*
