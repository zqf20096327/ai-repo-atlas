# timhagel/MeloTTS-Docker-API-Server

⭐ 57 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/timhagel/MeloTTS-Docker-API-Server) · 个人维护

**用 Docker 将 MeloTTS 语音合成封装为 HTTP API 的服务器镜像**

将 MyShell 的 MeloTTS 模型打包为 Docker 镜像，通过 REST API 接收文本并返回音频文件。支持六种语言（英语、西语、法语、中文、日语、韩语）与五种英语音色，可按请求调整语速；同一镜像可在 CPU 或 NVIDIA GPU 上运行。首次请求需下载模型，服务器在闲置 15 分钟后自动卸载模型释放内存，空闲超时可配置；附带交互式 API 文档页。MIT 许可，底层使用 MyShell 的 MeloTTS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 docker run 命令启动 TTS 服务，HTTP 请求返回 wav 音频
- 六种语言合成，省略 speaker_id 时自动选择兼容音色
- 同一镜像支持 CPU 与 NVIDIA GPU
- 闲置 15 分钟自动卸载模型，超时可通过 MODEL_IDLE_TIMEOUT 配置

## 适用场景

- 给自己应用的后端加一个文本转语音接口
- 在本地用 HTTP 调用方式批量生成多语言配音音频
- 在服务器上以容器方式部署可随时替换的 TTS 服务

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  Turn text into speech in six languages with one HTTP request.
> L17: docker run --name melotts-server -p 127.0.0.1:8888:8080 timhagel/melotts-api-server:latest

## 星数曲线

```mermaid
xychart-beta
    title "timhagel/MeloTTS-Docker-API-Server 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 54 --> 58
    line [55, 56, 57, 57]
```

2026-12-18 55 → 2026-12-30 57（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `310c80b4862c` · [字段定义](../../DATASET.md)*
