# kilolonion/agent-vscreen

⭐ 284 · Kotlin · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给手机/电脑/云端的 AI agent 提供安卓后台虚拟屏操作能力**

在安卓手机上创建不可见的虚拟显示器，让运行在手机、电脑或云端的 AI agent 通过 vscreen CLI、MCP 或 HTTP 在副屏上打开和操作应用，主屏不被占用；悬浮窗实时镜像并可随时接管或停止。手机本身不运行 AI 模型（model-agnostic），通过 Shizuku 或 root 获取权限；提供按 agent 的 token 与权限表、支付/高风险操作需生物识别或 PIN 确认，远程连接走内置 Tailscale/SSH，公共 MCP 默认关闭且为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 隔离虚拟屏上后台执行点击、滑动、输入并逐步校验，不占用主屏
- 接入方式覆盖 CLI / MCP / HTTP，支持本地、Tailscale 私有远程与实验性公共 MCP
- 每个 agent 独立 token 与六级权限表，高风险操作需生物识别/PIN 确认
- 合并只读无障碍与端侧 OCR（PP-OCRv6 / ML Kit）提供屏幕感知与回放

## 适用场景

- 让 agent 在后台操作应用的同时自己继续使用手机主屏
- 通过电脑或云端 agent 远程操控手机应用
- 给手机上的多个 agent（Minis、Eta、RikkaHub、Muse 等）统一分配受控的屏幕操作通道

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 90 --> 301
    line [107, 125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284]
```

2026-11-17 107 → 2026-12-16 284（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `02469652e150` · [字段定义](../../DATASET.md)*
