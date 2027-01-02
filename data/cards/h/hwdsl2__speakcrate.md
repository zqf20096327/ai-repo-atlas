# hwdsl2/speakcrate

⭐ 35 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hwdsl2/speakcrate) · [官网](https://speakcrate.com) · 组织维护 · 中文 README

**自托管文本转语音 API：兼容 OpenAI 接口的 Kokoro 语音服务**

SpeakCrate 是基于 Kokoro 模型的自托管文本转语音 API 服务器，以 Docker 镜像形式发布。提供 OpenAI 兼容的 /v1/audio/speech 端点，支持 OpenAI 语音名别名映射到本地 Kokoro 音色，54 个音色覆盖 9 种语言，支持逐句流式输出（audio/SSE）与 6 种音频格式。模型（约 320 MB）首次启动时下载并缓存，可用 KOKORO_LOCAL_ONLY 离线运行；支持 Bearer token 认证与环境变量/文件方式配置密钥。CPU（amd64/arm64）与 NVIDIA GPU（CUDA，仅 amd64）均可部署。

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

- OpenAI 兼容语音端点，可直接被 OpenAI SDK 与应用调用
- 54 个音色、9 种语言，支持语音名别名映射
- 逐句流式输出（audio/SSE），6 种输出格式（mp3/wav/flac/opus/aac/pcm）
- 离线模式（预缓存模型）与持久化模型缓存

## 适用场景

- 在自有服务器上部署私有文本转语音服务
- 为兼容 OpenAI 语音接口的应用提供本地 TTS 后端
- 无外网的离线/气隙环境语音合成
- 在树莓派等 arm64 设备上运行 TTS 服务

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: SpeakCrate is a self-hosted text-to-speech API powered by Kokoro. It provides an OpenAI-compatible speech endpoint, 
> L13: - **OpenAI-compatible API:** `POST /v1/audio/speech` for text-to-speech requests from compatible OpenAI SDKs and ap
> L17: - **Streaming audio:** set `stream_format` to `"audio"` or `"sse"` to receive audio as each sentence is synthesized

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/speakcrate 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-12-04 31 → 2027-01-02 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `11d444e4828f` · [字段定义](../../DATASET.md)*
