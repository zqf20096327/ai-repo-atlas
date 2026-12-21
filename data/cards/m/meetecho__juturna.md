# meetecho/juturna

⭐ 27 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/meetecho/juturna) · [官网](https://meetecho.github.io/juturna/index.html) · 组织维护

**给开发者快速搭实时 AI 音视频数据管道的 Python 框架**

Juturna 是面向音频、视频与任意数据流的实时 AI 管道 Python 框架，用于快速原型搭建并可直接部署为 HTTP 服务，重负载节点可分布到其他机器。核心机制：JSON 文件声明节点与连接、节点以独立 worker 运行（默认线程、浏览器内为 Web Workers）、节点可打包为 Python 包复用，并提供日志、失败计数与可选消息级遥测。需 Python 3.12+，MIT 许可，支持 SemVer。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 声明式管道：一个 JSON 文件加若干 Python 节点组成工作管道
- 每个节点独立 worker 运行，线程实现，浏览器内用 Web Workers
- 节点级日志、失败计数与可选消息遥测
- 节点可打包为 Python 包分享复用

## 适用场景

- 用 VAD + Whisper 搭建流式语音转录管道
- 把音频/视频处理原型直接跑成 HTTP 服务
- 将重计算节点分布到其他机器运行

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L24: **Juturna** is a Python framework for **real-time AI pipelines** on audio,
> L27: minutes, and the same pipeline then runs behind an HTTP service, with its
> L48: detector cuts it into speech segments, Whisper transcribes them and the

## 星数曲线

```mermaid
xychart-beta
    title "meetecho/juturna 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-10", "2026-12-21"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-22 25 → 2026-12-21 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `04ffd8f1d084` · [字段定义](../../DATASET.md)*
