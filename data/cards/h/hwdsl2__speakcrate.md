# hwdsl2/speakcrate

⭐ 32 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/hwdsl2/speakcrate) · [官网](https://speakcrate.com) · 组织维护 · 中文 README

**自托管 TTS API：兼容 OpenAI 语音端点，本地生成语音**

基于 Kokoro 模型的自托管文本转语音 API，以 Docker 镜像形式发布（原 docker-kokoro，镜像名 hwdsl2/kokoro-server）。提供 OpenAI 兼容的 POST /v1/audio/speech 端点，兼容 OpenAI SDK 与应用的语音名别名；支持 9 种语言 54 个音色、按句流式输出（audio/SSE）、六种音频格式、API key 鉴权与密钥文件挂载。CPU（amd64/arm64）或 NVIDIA GPU（CUDA，仅 amd64）运行，模型约 320 MB 首次启动下载并缓存，支持 KOKORO_LOCAL_ONLY 离线部署。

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

- OpenAI 兼容语音端点，接受 OpenAI 音色别名映射到 Kokoro 音色
- 9 种语言 54 个音色，audio/SSE 流式输出与 6 种格式
- CPU（amd64/arm64）与 NVIDIA GPU（:cuda 镜像）部署
- 离线模式（KOKORO_LOCAL_ONLY）与模型持久化缓存

## 适用场景

- 在自有服务器上部署私有 TTS 服务，音频不出本机
- 用现有 OpenAI SDK/应用对接本地语音合成
- 内网或隔离环境离线运行语音合成
- 树莓派/Graviton 等 arm64 设备上运行 TTS

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: SpeakCrate is a self-hosted text-to-speech API powered by Kokoro. It provides an OpenAI-compatible speech endpoint, 
> L15: - **OpenAI-compatible API:** `POST /v1/audio/speech` for text-to-speech requests from compatible OpenAI SDKs and ap
> L17: - **Voices and languages:** 54 high-quality voices across 9 languages (English, Japanese, Chinese, Spanish, French,

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/speakcrate 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-12-05", "2026-12-10"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-11 31 → 2026-12-10 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `02066f439320` · [字段定义](../../DATASET.md)*
