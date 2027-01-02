# manzolo/openai-whisper-docker

⭐ 183 · Shell · MIT · 推送 2026-12-13 · [GitHub](https://github.com/manzolo/openai-whisper-docker) · 个人维护

**Docker 镜像封装 OpenAI Whisper，本地转写音频为文字**

非官方社区维护的 Docker 封装，为运行 OpenAI Whisper 提供开箱环境：基于 Ubuntu 24.04 与 Python 3.12，内置全部依赖。提供 GPU 与 CPU 两种镜像（latest 约 13 GB，cpu 约 3.5 GB），通过 transcribe.sh 或 docker run 一行命令转写单个或批量音视频文件，自动检测语言，支持 srt/vtt/txt/json/tsv 输出格式与 tiny/small/turbo/large-v3 模型选择；GPU 模式需 NVIDIA Container Toolkit。默认下载 turbo 模型约 1.6 GB 缓存于本地 models 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- git clone 后一条脚本命令即可转写，转写结果输出到音频旁
- GPU/CPU 双镜像，批量转写脚本跳过已转写文件
- 支持 srt/vtt/txt/json/tsv 五种输出格式与多模型选择
- 每月及每次 main 分支推送自动重建镜像，可按日期标签固定版本

## 适用场景

- 不用配 Python 环境直接在本地转写录音为文字
- 批量把音视频文件转成字幕文件
- 在仅有 CPU 的机器上运行 Whisper（换用 cpu 镜像）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: This Docker image provides a convenient environment for running OpenAI Whisper, a powerful automatic speech recognit
> L28: The transcript appears next to the audio file, with `.txt` in place of `.mp3`. For the samples: "The quick brown fo
> L34: docker run --rm --gpus all -v ${PWD}/models:/root/.cache/whisper -v ${PWD}/audio-files:/app ghcr.io/manzolo/openai-

## 星数曲线

```mermaid
xychart-beta
    title "manzolo/openai-whisper-docker 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 178 --> 185
    line [179, 180, 181, 182, 183, 184, 184]
```

2026-12-04 179 → 2027-01-02 184（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6333a513705b` · [字段定义](../../DATASET.md)*
