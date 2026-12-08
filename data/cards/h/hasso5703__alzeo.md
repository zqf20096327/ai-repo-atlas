# hasso5703/alzeo

⭐ 294 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 装成私有 AI 服务器**

面向 NVIDIA DGX Spark 及各厂 GB10 主机的开源安装器：一条 curl 命令装好带内存管理的推理服务栈（SGLang/vLLM 引擎）、OpenAI 与 Anthropic 兼容 API、浏览器驾驶舱（cockpit）与本地 coding agent 接线（opencode）。核心机制是统一内存池中的十六个可切换"模型泳道"：镜像按 digest 钉住、服务泳道安装前自证、Load 按钮在笔记本或手机上换道；并给出各模型实测吞吐与基准方法。README 另有型号对比数据与外部引用列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装并更新全套服务栈，含浏览器 cockpit
- OpenAI 与 Anthropic 兼容 API，opencode 接本地模型
- 统一内存池泳道机制：按 digest 钉版本、安装前自证、一键 Load 换道
- 多模态泳道：文本、图像生成（Qwen-Image 2.1）、视频生成（MiniMax-H3）、ASR/TTS

## 适用场景

- 把 DGX Spark/GB10 盒子一键变成不出网关的私有模型服务器
- 在一台 128 GB 统一内存机器上轮流跑多个大模型泳道
- 让 Claude Code、Copilot、Cursor 等客户端指向本地模型
- 从手机或笔记本浏览器管理盒子上的模型加载与显存占用

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L58: - **Clients that work out of the box.** OpenAI- and Anthropic-compatible APIs, opencode wired to
> L98: One command installs a boot-persistent, hardened serving stack on a single DGX Spark,
> L109: built at its first Load from the cockpit (`--all-weights` builds and proves them all at install). One cockpit driv

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 248 --> 298
    line [252, 257, 258, 259, 264, 265, 267, 268, 270, 271, 272, 273, 276, 277, 279, 280, 288, 294, 294]
```

2026-11-08 252 → 2026-12-08 294（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ca2f0712f0aa` · [字段定义](../../DATASET.md)*
