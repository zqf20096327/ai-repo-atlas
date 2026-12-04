# morriszdweck/liquid-agent

⭐ 44 · JavaScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/morriszdweck/liquid-agent) · 个人维护

**macOS/Linux 本地运行的隐私 AI 代理，模型完全离线执行**

在用户电脑上全本地运行 LFM3 1.7B 与 LFM3 Omni 2B 的代理应用，通过浏览器界面提供 Markdown 聊天、命令执行、文件读写、网页搜索、提醒、剪贴板与 Betterwright 网页操作；Omni 2B 同时承担语音对话、听写、图像与屏幕理解，内置 Auto 150M 分类器提供三种审批安全模式。项目文件夹沙箱（macOS sandbox-exec / Linux bubblewrap）限制工具访问范围，支持手机端端到端加密的远程控制。本地引擎为 llama.cpp，可选用 Vulkan/CUDA 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LFM3 Omni 2B 单模型承载语音、视觉与文本，支持打断式语音对话
- Auto 150M 分类器实现分级审批（Ask/Approve for Me/Full Auto）
- 项目文件夹沙箱限制文件工具与 shell 命令可访问路径
- 可从 Hugging Face 导入自定义 GGUF 模型并自动选择合适量化

## 适用场景

- 在无网络的本地环境使用代理执行文件与命令操作
- 通过语音与摄像头和本地模型实时对话
- 用手机远程查看和操控家中电脑上的代理

## 场景标签

`AI 助手` `语音 Agent` `推理引擎` `模型量化` · 领域:对话与助手

## 证据(README 行号)

> L3: A private AI agent for your Mac or Linux computer that runs **LFM3 1.7B** and **LFM3 Omni 2B** entirely on your comp
> L10: - **Three safety modes**: *Ask for Approval*, *Approve for Me* and *Full Auto*. Approve for Me needs the Auto 150M 
> L70: |AI engine|llama.cpp server, latest release|~30 MB|

## 星数曲线

```mermaid
xychart-beta
    title "morriszdweck/liquid-agent 星数(近 10 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-23", "2026-12-02", "2026-12-04"]
    y-axis "stars" 4 --> 47
    line [7, 16, 20, 28, 39, 41, 42, 43, 44, 44]
```

2026-10-30 7 → 2026-12-04 44（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fb4600f5e151` · [字段定义](../../DATASET.md)*
