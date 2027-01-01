# workaipvlinh-byte/qwen4-35b-a3b-desktop-ui

⭐ 31 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/workaipvlinh-byte/qwen4-35b-a3b-desktop-ui) · 个人维护

**Windows 桌面界面：本地运行 Qwen4-35B-A3B 并带记忆与文件处理**

为单一模型 Qwen4-35B-A3B 设计的 Windows 桌面聊天界面，启动并驱动 llama.cpp 的 llama-server 于本机 127.0.0.1，不调用云端 API。功能含五步首启设置（检测显卡/内存/磁盘、从 Hugging Face 下载模型与 llama.cpp、自动调参测速）、长期记忆分组管理、超 30 条消息自动摘要压缩、文件附件与工作目录内受审批的读写、Skills 步骤文件、Word/PDF 导出、密码保护的局域网/Tailscale 远程访问。限制：仅 Windows，未测试其他 GGUF 模型，与阿里巴巴/Qwen 团队无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五步首启设置：硬件检测、断点续传下载、按显存自动选上下文与测速调参
- 长期记忆分 Profile/Projects/To-dos 三组，含 Considering 确认与 Fading 机制
- 超长对话自动折叠为摘要，保留目标、决定、数字与待办
- llama-server 崩溃后自动重启（10 分钟内最多 3 次）

## 适用场景

- 在无网络的 Windows PC 上离线使用本地大模型聊天
- 让助手记住个人偏好与待办并在后续对话中使用
- 通过手机或笔记本远程访问家里电脑上的模型
- 为 Pi/OpenCode 等终端编程 agent 提供本地模型服务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A desktop interface made for one model: **Qwen4-35B-A3B** running on your own Windows PC. The model does the thinkin
> L7: Defaults such as the 128k context, the mixture-of-experts offload settings and the reasoning levels are tuned for Qw
> L128: - An NVIDIA GPU with recent drivers. 12 GB of VRAM is the smallest tested for Qwen4-35B-A3B at Q4; 16 GB or more i

## 星数曲线

```mermaid
xychart-beta
    title "workaipvlinh-byte/qwen4-35b-a3b-desktop-ui 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-28", "2027-01-01"]
    y-axis "stars" 19 --> 33
    line [20, 25, 27, 28, 31, 32, 31, 31]
```

2026-12-12 20 → 2027-01-01 31（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `19f5a80c1d2a` · [字段定义](../../DATASET.md)*
