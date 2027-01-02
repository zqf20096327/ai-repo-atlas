# namanwtf/atom

⭐ 12 · Kotlin · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/namanwtf/atom) · [官网](https://namanwtf.github.io/atom/) · 个人维护

**安卓设备上的开源 AI agent：替你操作应用并本地跑 Linux**

ATOM 是一款 Android 端的开源 AI agent 应用（GPL-3.0，APK 约 7MB）：读取屏幕、模拟点击输入来操作应用，内置多会话终端与 PRoot/chroot Linux 环境（Alpine/Debian），支持后台定时任务与设备事件自动化。内置 14 家模型服务商接入，也支持任意 OpenAI/Anthropic 兼容端点与设备端离线模型（LiteRT-LM、llama.cpp）。无账号、无遥测；通过无障碍服务操作应用，深度设备控制需 root/Shizuku。仅支持 Android 14+ ARM64，界面为英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取屏幕并模拟点击输入，操作后复核结果，支持一键撤销
- 手机端 PRoot/chroot Linux 环境与多会话终端，可写代码并自修复运行错误
- 内置 14 家模型服务商，兼容 OpenAI/Anthropic 端点，支持设备端离线模型
- Memory 可读写、GitHub 仓库安装 Skills、MCP 服务器与并行子代理

## 适用场景

- 让 agent 代为操作手机应用并自动确认完成
- 在手机上运行 Linux 命令、跑脚本并让 agent 修错
- 定时/事件触发自动化（如每日提醒、汇总通知）
- 无账号、无遥测的本地优先 AI 助手使用方式

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: ATOM. Your phone finally has an agent of its own. It reads the screen, taps through apps, runs real Linux tools and 
> L42: **14 providers built in:** OpenAI, Anthropic, Gemini (AI Studio and Vertex AI), DeepSeek, Qwen (Alibaba Bailian), K

## 星数曲线

```mermaid
xychart-beta
    title "namanwtf/atom 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 4, 5, 6, 7, 8, 9, 10, 12, 12]
```

2026-12-10 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0f0ddf4c8e74` · [字段定义](../../DATASET.md)*
