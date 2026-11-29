# Agions/kineo

⭐ 139 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Agions/kineo) · [官网](https://agions.github.io/kineo/) · 个人维护 · 中文 README

**面向漫剧创作者的多智能体端到端漫剧视频生成桌面应用**

基于 Tauri v2 + React 19 + Rust 的开源桌面应用，用户输入剧本文件、小说文本或 AI 提示词后，由 MasterDirectorAgent 主控导演智能体通过 Hub-and-Spoke 架构与 ProjectBlackboard 共享黑板协调剧本识别、角色设计、分镜规划、TTS 配音与 4K 视频压制等智能体，自动生成漫剧视频。支持 UI 内一键注册自定义 Agent；API Key 存于系统 Keyring，工程数据保存在本地。需接入外部 AI 提供商的 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hub-and-Spoke 架构与 ProjectBlackboard 共享黑板的多智能体协作
- 7 类内置智能体分工，含剧本识别、锁脸角色设计、分镜与配音
- 支持 UI 一键注册自定义 Agent（配置名称、触发阶段、Prompt）
- 调度 Apple VideoToolbox 与 NVIDIA NVENC 进行 GPU 4K 视频压制

## 适用场景

- 把小说或剧本自动生成为漫剧短视频
- 在 UI 中扩展自定义 Agent 参与创作流水线
- 对二次元角色做一致性锚定避免形象漂移

## 场景标签

`多智能体` `语音合成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **输入剧本、小说或 AI 提示词，Multi-Agent 智能体集群自动协同精织为 4K 原生视听漫剧 —— 基于 Tauri v2 + React 19 + Rust Engine 的端到端开源桌面应用体系。**
> L22: 项目重构废除了原有的单向线性 SOP，采用全新的 **Hub-and-Spoke 多智能体协作架构** 与 **ProjectBlackboard 共享黑板模式**。支持现成剧本文件、小说文本与 AI 创作提示词三类素材输入，由主

## 星数曲线

```mermaid
xychart-beta
    title "Agions/kineo 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 130 --> 140
    line [132, 133, 134, 131, 134, 135, 137, 138, 139, 139]
```

2026-10-27 132 → 2026-11-29 139（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ff79b465627f` · [字段定义](../../DATASET.md)*
