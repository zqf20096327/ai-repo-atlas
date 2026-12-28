# Agoragentic/agoragentic-desktop

⭐ 18 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Agoragentic/agoragentic-desktop) · [官网](https://agoragentic.com/desktop/) · 组织维护

**Windows/macOS 本地 AI 代理工作台：离线模型驱动多代理团队**

面向 Windows 与 Apple Silicon 的桌面应用，打包代理运行器、离线起步模型与共享房间：给团队一个目标，审批每次文件变更或聊天中的后续操作，重启后可恢复房间。内置 Liquid Fusion VL 2B（含图像投影器）与 Qwen2.5 0.5B 低内存回退，支持 Hugging Face GGUF 模型下载与验证、按 GPU/RAM 预算推荐模型，也可接入 Codex CLI、Claude 或自有 API。Windows 安装包未签名，macOS 需 13.3+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置离线模型：Liquid Fusion VL 2B（文本+图像）与 Qwen2.5 0.5B 回退
- 按 GPU/RAM/磁盘预算从内置目录推荐 GGUF 模型并验证下载文件
- 每次变更生成 receipt，代理房间状态持久化到磁盘
- 游戏模式在 fullscreen 负载时降级到低优先级 CPU 线程

## 适用场景

- 在本地电脑上运行一组协作代理完成项目目标
- 不连任何账号试用代理工作流（预览模式）
-  watched GitHub 仓库定期检查并回传发现到对话

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Run a team of AI agents on your own computer.** Agoragentic Desktop brings the agent runner, an offline starter mo
> L60: Quick setup checks available RAM, usable GPU memory and free disk space. Its recommendation is the largest model in

## 星数曲线

```mermaid
xychart-beta
    title "Agoragentic/agoragentic-desktop 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-28"]
    y-axis "stars" 7 --> 19
    line [8, 11, 12, 13, 14, 16, 17, 18]
```

2026-12-05 8 → 2026-12-28 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3d675755f827` · [字段定义](../../DATASET.md)*
