# alexeyw/knotwork

⭐ 62 · Kotlin · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/alexeyw/knotwork) · 个人维护

**给 Android 用户的可自组装本地 AI agent：模型在手机上运行**

一个在手机端运行语言模型的 Android 应用：推理默认通过 LiteRT-LM 在设备上完成，用户可在应用内或离线浏览器编辑器中以 14 种节点类型组装 pipeline（输入、本地 LLM、可选云 LLM、工具调用、路由、评估等）。默认对敏感或破坏性工具调用（写文件、调用 MCP 服务器工具）暂停等待用户确认；支持分享目标、启动器快捷方式、时间/充电/Wi-Fi 触发器；数据库用 SQLCipher 加密，运行可按记录的 seed 与模型文件哈希逐字节复现。要求 Android 14+ 与约 2 GB 可用内存；不执行 agent 自写代码，也不操作其他应用的界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- on-device 推理（LiteRT-LM），典型对话不出设备
- 14 种节点的 pipeline 编辑器（应用内 + 离线 HTML 浏览器编辑器）
- MCP 工具调用与敏感操作默认等待用户确认
- 运行级可复现验证：记录 seed/采样器/模型 SHA-256，可逐字节比对

## 适用场景

- 把分享的文章或截图在本地转成结构化笔记存入工作区
- 用时间、充电、Wi-Fi 触发器自动运行指定 pipeline
- 接入自建 Ollama/vLLM 服务器或云 provider 作为可选 LLM 后端
- 需要核验每次 agent 运行过程与输出可复现性的场景

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: > **An AI agent you build, not just prompt.** A local-first Android agent whose
> L20: Knotwork is an Android app that runs a language model on your phone and lets
> L22: **on-device** through LiteRT-LM (Google's

## 星数曲线

```mermaid
xychart-beta
    title "alexeyw/knotwork 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 13 --> 66
    line [24, 26, 30, 31, 33, 35, 36, 17, 49, 51, 52, 53, 55, 56, 58, 59, 60, 62, 62]
```

2026-10-27 24 → 2026-11-29 62（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `36b7d7c3caaa` · [字段定义](../../DATASET.md)*
