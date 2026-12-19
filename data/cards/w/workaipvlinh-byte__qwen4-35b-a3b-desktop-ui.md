# workaipvlinh-byte/qwen4-35b-a3b-desktop-ui

⭐ 32 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/workaipvlinh-byte/qwen4-35b-a3b-desktop-ui) · 个人维护 · 中文 README

**面向 Windows 用户的 Qwen4-35B-A3B 本地桌面聊天界面**

针对单一模型 Qwen4-35B-A3B 的非官方 Windows 桌面界面：应用启动并驱动 llama.cpp 的 llama-server 在本机运行模型，不调用云端 API，数据存于本地 SQLite。提供五步首次设置（检测显卡/内存/驱动、从 Hugging Face 下载 GGUF 模型与 llama.cpp、自动调参测速）、长期记忆管理、长对话自动压缩摘要、文件附件读取、受密码保护的局域网/Tailscale 远程访问、Word/PDF 导出、技能文件机制与备份恢复。界面提供英文与越南语。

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

- 启动并驱动 llama.cpp 的 llama-server，全程本地运行、不调用云 API
- 首次运行五步设置：硬件检测、模型与 llama.cpp 下载（SHA-256 校验、断点续传）、自动调参测速
- 长期记忆分组管理（Profile/Projects/To-dos）与长对话自动压缩摘要
- 单文件夹内受审批控制的文件读写，以及 Word/PDF 导出与 zip 备份恢复

## 适用场景

- 在本地 NVIDIA 显卡上离线运行 Qwen4-35B-A3B 进行聊天
- 让助手跨会话记住个人偏好、项目与待办事项
- 通过手机或笔记本远程访问家里电脑上的本地模型
- 把本地模型共享给 Pi、OpenCode 等终端编码 agent 使用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A desktop interface made for one model: **Qwen4-35B-A3B** running on your own Windows PC. The model does the thinkin
> L7: Defaults such as the 128k context, the mixture-of-experts offload settings and the reasoning levels are tuned for Qw

## 星数曲线

```mermaid
xychart-beta
    title "workaipvlinh-byte/qwen4-35b-a3b-desktop-ui 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 33
    line [20, 25, 27, 28, 31, 32, 32]
```

2026-12-12 20 → 2026-12-19 32（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `468d855d4783` · [字段定义](../../DATASET.md)*
