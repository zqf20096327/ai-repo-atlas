# finettt/DroidClaw

⭐ 40 · Java · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/finettt/DroidClaw) · [官网](https://finett.undo.it/droidclaw) · 个人维护

**手机端本地运行的 Android 个人 AI 助理应用**

以原生 Android/Java 应用形式在手机上运行个人 AI 助理，无需 root。接入 OpenAI 与 Anthropic 兼容 API，用户可配置任意提供商与模型。Agent 通过 PRoot 运行的 Ubuntu 24.04 镜像执行 shell 命令（带 apt/pip），具备沙盒文件系统、屏幕操作（点击/滑动/输入/读取 UI 树）、日历读写、子 Agent 工作流等工具；也支持经 SSH 在远程主机执行命令。安装来自 releases 页面下载，开发者需 Java 21 与 Python 3.11 或 Nix 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 root 运行 on-device Ubuntu 镜像（PRoot），提供真实 shell 与 apt/pip
- 接入 OpenAI/Anthropic API，支持配置多个提供商与模型
- Agent 可操作设备：打开应用、点击/滑动/输入、读取 UI 树
- 从 JSON 模板扇出到多个带限定工具的子 Agent 工作流

## 适用场景

- 把手机变成可执行 shell 与文件操作的 AI 助理
- 通过自然语言让 Agent 控制手机应用与屏幕
- 在手机上让 Agent 管理日程与日历事件
- 用子 Agent 工作流拆解并并行处理请求

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **DroidClaw** is a personal AI assistant that runs on your phone **without root**, as a native Android/Java app. Yo
> L14: You can connect any provider/model to the app. It supports both the OpenAI and Anthropic APIs, so you can easily st

## 星数曲线

```mermaid
xychart-beta
    title "finettt/DroidClaw 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-12-06"]
    y-axis "stars" 35 --> 41
    line [36, 38, 39, 40, 40]
```

2026-11-06 36 → 2026-12-06 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2baf8c272bb3` · [字段定义](../../DATASET.md)*
