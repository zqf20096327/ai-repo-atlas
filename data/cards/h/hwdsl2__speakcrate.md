# hwdsl2/speakcrate

⭐ 35 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hwdsl2/speakcrate) · [官网](https://speakcrate.com) · 个人维护 · 中文 README

**自托管 TTS API 服务器：用 Kokoro 生成语音**

基于 Kokoro 模型的自托管文本转语音 API 服务器，以 Docker 镜像形式分发（镜像名 hwdsl2/kokoro-server，前身为 docker-kokoro）。提供 OpenAI 兼容的 /v1/audio/speech 端点，支持 54 个声音、9 种语言、流式音频（audio/SSE）与 6 种输出格式；支持 OpenAI 声音名别名映射到本地声音。部署于 CPU（amd64/arm64）或 NVIDIA GPU（CUDA，仅 amd64），可离线运行（预缓存模型），首次启动自动下载并缓存约 320 MB 模型， fresh 安装自动生成 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容语音端点，OpenAI SDK/应用可直接调用
- 54 个声音覆盖 9 种语言，支持 OpenAI 声音别名映射
- 流式输出（audio/SSE）与 mp3/wav/flac/opus/aac/pcm 六种格式
- KOKORO_LOCAL_ONLY 离线模式与持久化模型缓存

## 适用场景

- 自托管 TTS 服务，音频数据不出本机
- 用 OpenAI 兼容客户端接入本地语音合成
- 无外网的隔离环境中用预缓存模型合成语音
- 在树莓派等 arm64 设备上运行 TTS 服务器

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: SpeakCrate is a self-hosted text-to-speech API powered by Kokoro. It provides an OpenAI-compatible speech endpoint, 
> L15: - **OpenAI-compatible API:** `POST /v1/audio/speech` for text-to-speech requests from compatible OpenAI SDKs and ap
> L21: - **CPU and GPU support:** run on CPU or use the `:cuda` image for NVIDIA GPU acceleration.

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/speakcrate 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-12-03 31 → 2027-01-01 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2c7e4581eb8c` · [字段定义](../../DATASET.md)*
