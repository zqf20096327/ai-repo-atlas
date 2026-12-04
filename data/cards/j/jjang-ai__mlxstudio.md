# jjang-ai/mlxstudio

⭐ 1,000 · 推送 2026-12-02 · [GitHub](https://github.com/jjang-ai/mlxstudio) · [官网](https://mlx.studio) · 组织维护

**Mac 用户本地运行 LLM 的原生推理服务应用**

面向 Apple Silicon 的原生 macOS 应用，封装 vMLX 推理服务器：通过应用内界面浏览并下载 Hugging Face 模型，提供聊天、视觉问答、工具调用、图像生成、语音转写（Whisper）与文字转语音（Kokoro），并在 localhost 暴露 OpenAI 兼容 HTTP API。基于 Apple MLX 框架做 GPU 加速推理，内置 Python 3.12 环境与全部依赖，DMG 安装即用；需 macOS 14+ 与 Apple Silicon 芯片，另提供源码构建与 PyPI CLI 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容本地 API 服务器（/v1/chat/completions、/v1/responses）
- 应用内直接浏览下载 Hugging Face 模型，无需 Python 与终端配置
- 支持视觉模型、推理模型、工具调用与扩散模型图像生成
- 引擎特性：连续批处理、投机解码、KV 缓存量化、前缀缓存

## 适用场景

- 在 Mac 上以图形界面本地运行大语言模型
- 为兼容 OpenAI API 的客户端提供本地推理服务
- 本地进行多模态（图像输入/图像生成/语音）任务
- 对模型做格式转换、量化与诊断检查

## 场景标签

`推理引擎` `图像生成` `语音识别` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L12: MLX Studio is a full-featured macOS app that wraps the vMLX inference server — large language models, vision models
> L49: - **OpenAI-Compatible API** -- HTTP server on `localhost` for any compatible client
> L79: |**Server**|OpenAI-compatible API server (`/v1/chat/completions`, `/v1/responses`)|

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/mlxstudio 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 987 --> 1001
    line [989, 991, 988, 990, 991, 990, 991, 992, 993, 994, 996, 998, 1000, 1000]
```

2026-11-01 989 → 2026-12-04 1,000（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `68a5996292a9` · [字段定义](../../DATASET.md)*
