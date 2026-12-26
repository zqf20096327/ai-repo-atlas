# kilolonion/agent-vscreen

⭐ 320 · Kotlin · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**安卓手机后台虚拟屏：让手机/电脑/云端的 AI agent 操作应用**

在安卓 11+ 手机上创建一块不可见的虚拟显示屏，AI agent 可在副屏上打开应用、点击、滑动、输入并逐步校验结果，主屏使用不受影响；悬浮窗实时镜像 AI 操作，长按即可随时接管或中止。手机侧不运行任何模型，通过 vscreen CLI、MCP 或 HTTP 接入外部 agent。权限基于 Shizuku（或兼容分支）或 Root，每个 agent 有独立 token 与 6 档权限表，支付等高风险操作需生物识别/PIN 确认。远程访问经内置 Tailscale/SSH，公共 MCP 为实验性并默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 隔离虚拟显示屏上的后台执行：打开应用、点击、滑动、输入并逐步校验
- 悬浮窗实时镜像与长按 0.5 秒接管/停止的人工介入机制
- 每 agent 独立 token 与 Look only/Steady/Easy/Full 权限分级，支付需生物识别/PIN 确认
- 接入方式覆盖 vscreen CLI、MCP、HTTP，远程经 Tailscale（支持 Headscale）/SSH

## 适用场景

- 让手机上的 agent 在后台屏上开应用跑任务，同时继续用主屏
- 通过电脑或云端的 agent 远程操控手机应用
- 为多 agent 场景分配独立的连接 token 与操作权限
- 涉及支付或敏感操作时要求手机上人工确认

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L17: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L48: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 164 --> 334
    line [178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315, 320]
```

2026-11-27 178 → 2026-12-26 320（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ad76dafe0850` · [字段定义](../../DATASET.md)*
