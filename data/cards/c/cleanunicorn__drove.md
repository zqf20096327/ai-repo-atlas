# cleanunicorn/drove

⭐ 11 · Python · 推送 2026-12-24 · [GitHub](https://github.com/cleanunicorn/drove) · 个人维护

**本地 GGUF/MLX 模型管理器：统一 OpenAI 兼容端点与按需唤醒**

基于 llama.cpp 的本地模型管理工具，提供 `drove serve`/`drove chat`/`drove tune`/`drove observe` 四个组件，共享同一配置与模型库。服务器在 llama.cpp、Apple Silicon MLX、ONNX 语音识别与本地 TTS 之上暴露一个 OpenAI 兼容端点，模型首次请求时唤醒、空闲后休眠，KV 缓存跨切换保留；支持模型下载、按硬件自动调参、请求日志与 systemd/launchd 后台服务。面向在本机运行与管理本地模型的开发者，Linux/macOS 通过安装脚本或源码 Makefile 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容端点覆盖 GGUF/MLX/ONNX 语音转写/本地 TTS 后端
- 模型按需唤醒与空闲休眠，KV 缓存跨切换保留
- drove tune 检测 GPU/VRAM/RAM/CPU 并推荐 ctx_size、GPU offload 等设置
- drove chat 提供终端聊天与带工具审批的编码 agent

## 适用场景

- 在本机统一管理多个 GGUF/MLX 模型并通过 OpenAI 客户端调用
- 为本地模型连接编码 agent（pi/opencode/Kilo Code）
- 按本机硬件自动生成模型运行参数
- 录制与查看本地模型的请求/响应日志

## 场景标签

`推理引擎` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L6: drove puts one OpenAI-compatible endpoint in front of `llama.cpp`, Apple Silicon `MLX`, ONNX speech-to-text, and loc
> L173: One OpenAI-compatible endpoint (`http://127.0.0.1:8080/v1`) in front of every local
> L169: drove is four tools sharing one config and one model store.

## 星数曲线

```mermaid
xychart-beta
    title "cleanunicorn/drove 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-20 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `07f3893f2765` · [字段定义](../../DATASET.md)*
