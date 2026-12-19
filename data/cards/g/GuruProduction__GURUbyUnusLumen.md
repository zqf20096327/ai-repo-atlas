# GuruProduction/GURUbyUnusLumen

⭐ 27 · Kotlin · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/GuruProduction/GURUbyUnusLumen) · [官网](https://www.unuslumen.com) · 个人维护

**Android 本地 AI agent 应用：LLM 经 Linux shell 与 390 工具操控手机和网络**

一个侧载安装的 Android 应用，内置 Linux userland（bash、apt、Python、ffmpeg 等）与 390 个工具，用户指定任务后由外部接入的 LLM（本地 Ollama 或 Anthropic/OpenAI/Google/xAI API key）循环选工具、执行、读取结果直至完成。含持久化加密记忆引擎、20 个预置 agent、技能系统与每 30 分钟自触发的 Heartbeat。需 Android 8.0+，无需 root，AGPL-3.0 许可，维护者声明未做专业安全审计且代码 90% 由语言模型编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 Linux userland 与 390 个工具，模型可执行命令、调用工具并循环推进任务
- 167 项 Android 权限声明配合用户授权的权限层，写入后强制回读验证
- Rust 加密记忆引擎：事实按缓冲/情景/语义分层晋升，7 天半衰期强度衰减
- 公网流量默认走 Tor，API key 存于 Android Keystore（AES-256-GCM）

## 适用场景

- 用本地 Ollama 在手机上执行自动化任务且数据不出内网
- 让 agent 管理手机文件、日历、通知与短信等设备功能
- 通过 UPnP/SSH/Wake-on-LAN 等控制局域网设备
- 自建或从市场下载带专属工具集的 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **GURU is an Android app that ships a Linux shell and 390 tools, so a language model can work in it and act on your 
> L17: You give the model a job. It picks a tool and calls it. GURU checks the call against the permissions you've granted
> L7: You bring the model: Ollama on your own hardware, or your own key for Anthropic, OpenAI, Google or xAI. It runs comm

## 星数曲线

```mermaid
xychart-beta
    title "GuruProduction/GURUbyUnusLumen 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 22 --> 28
    line [23, 25, 26, 25, 26, 27, 27]
```

2026-11-20 23 → 2026-12-19 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b4641997ce1b` · [字段定义](../../DATASET.md)*
