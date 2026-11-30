# htobty/ReadyLLM

⭐ 102 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/htobty/ReadyLLM) · 个人维护 · 中文 README

**给本地 LLM 用户做参数调优与部署监控的可视化平台**

通过 Web 界面统一管理本地或 LAN 远程目标机上的 LLM 推理：支持 llama.cpp / vLLM / SGLang 一键启停与参数调整、WebSocket 实时推送 GPU/显存/吞吐/延迟曲线、两阶段自动参数搜索与基准测试，也可接入用户自有 LLM API 做多轮迭代调优；并基于 ComfyUI 提供文生图/文生视频能力。面向需要自建本地推理服务的开发者，需 Python 3.9+ 与 Node.js 18+ 运行控制端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段参数搜索调优，附显存可行性预检与基准测试
- WebSocket 实时监控 GPU 利用率、显存、吞吐与延迟
- 统一目标管理：本地或 SSH 远程机，自动探测 OS 与硬件
- 模型商店支持 hf-mirror / ModelScope / HuggingFace 三源下载

## 适用场景

- 给本机或局域网机器上的 llama.cpp/vLLM 服务找到适配硬件的启动参数
- 下载模型并一键部署推理服务
- 持续监控本地 LLM 服务的吞吐与延迟
- 用 ComfyUI 生成图像和视频内容

## 场景标签

`推理引擎` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Deploy, monitor, and tune large language models through a visual interface — plus image / video generation on top of
> L57: - **One-click deployment**: start / stop inference services (llama.cpp, vLLM, SGLang) with manually tweakable runti
> L59: - **Smart tuning**:

## 星数曲线

```mermaid
xychart-beta
    title "htobty/ReadyLLM 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-23", "2026-11-30"]
    y-axis "stars" 99 --> 103
    line [100, 101, 102, 100, 101, 102, 101, 102, 102]
```

2026-10-28 100 → 2026-11-30 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4e716d9b0f08` · [字段定义](../../DATASET.md)*
