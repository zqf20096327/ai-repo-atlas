# HippoxHQ/hippoxOS

⭐ 44 · TypeScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/HippoxHQ/hippoxOS) · [官网](https://hippoxos.vercel.app) · 组织维护 · 中文 README

**以自然语言为交互层的 AI 原生桌面操作系统**

HippoxOS 是一个 AI 原生桌面操作系统，以自然语言作为中央交互媒介，让用户通过对话控制与编排计算机资源。其自研 Hippox Kernel 不直接调度硬件，而是编排语言模型能力、驱动执行、工作流与资源访问控制；通过驱动系统将自然语言翻译为可执行指令。内置通用对话子系统（支持 ReAct、Batch、Chain、PlanAndExecute 四种工作流模式）与视频剪辑子系统（自研 NLE 引擎，含多轨时间线、多机位渲染、调色面板、混音器、录屏/摄像头/录音采集等）。Windows/macOS/Linux 提供安装包下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Hippox Kernel 负责语言模型编排、驱动调度、工作流编排与资源访问控制
- 支持 ReAct、Batch、Chain、PlanAndExecute 四种工作流模式
- 对话驱动的非线性视频剪辑：多轨时间线、多机位渲染、帧级剪辑、调色面板、音频混音器
- 内置全屏/窗口/区域/跟随鼠标录屏与摄像头、音频录制，直接进入时间线

## 适用场景

- 用自然语言完成视频剪辑、调色与字幕叠加
- 通过对话调度文件系统与自动化定时任务
- 非专业人员降低视频剪辑等专业软件的使用门槛

## 场景标签

`AI 助手` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L5: A native LLM operating system.
> L62: HippoxOS is an AI-native desktop operating system. It is not a collection of applications in the traditional sense,
> L64: HippoxOS is powered by the proprietary **Hippox Kernel**, an operating system kernel purpose-built for natural lang

## 星数曲线

```mermaid
xychart-beta
    title "HippoxHQ/hippoxOS 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 25 --> 45
    line [26, 27, 32, 36, 37, 38, 39, 40, 41, 42, 43, 44, 44]
```

2026-11-11 26 → 2026-12-10 44（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0ceca4573785` · [字段定义](../../DATASET.md)*
