# kilolonion/agent-vscreen

⭐ 220 · Kotlin · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**安卓手机后台副屏，供手机/电脑/云端的 AI agent 操作应用**

在 Android 11+ 设备上开启一个不可见的虚拟显示器，agent 可在其中打开应用、点按、滑动、输入并逐步校验，主屏幕不被占用；悬浮窗实时镜像并可长按接管或停止。不运行任何 AI 模型，通过 vscreen CLI、MCP 或 HTTP 三种协议接入任意 agent，连接模式分本地、Tailscale/SSH 私有远程和实验性公网 MCP；按 agent 发放 token 与权限表，支付类操作需生物识别/PIN 确认。需要 Shizuku 或 root 授权，提供 APK 安装与源码构建两条路径。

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

- 在隔离虚拟显示器上执行点击/滑动/输入并逐步校验
- CLI / MCP / HTTP 三种协议，模型无关接入
- 悬浮窗接管/停止、ask/teach/handoff 人机协作机制
- 端上 OCR（PP-OCRv6/ML Kit）与屏幕变化感知、回放、后台监视

## 适用场景

- 让手机上的 agent 在后台开计时器、操作应用而不打断我刷网页
- 电脑或云端的 agent 通过 MCP 远程控制手机应用
- 给不同 agent 分配不同权限，高危操作需 PIN 确认

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 23 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 32 --> 237
    line [49, 56, 61, 65, 67, 78, 107, 125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220]
```

2026-11-10 49 → 2026-12-05 220（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a21b1e58720c` · [字段定义](../../DATASET.md)*
