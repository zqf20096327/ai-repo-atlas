# zephyr7030/HarnessGeek

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/zephyr7030/HarnessGeek) · 个人维护 · 中文 README

**给刷机用户的 root AI 智能体：手机上执行脚本/操作应用/改 APK**

以 Magisk/KernelSU/APatch 模块形式部署在 Android 手机上的 AI agent：root 守护进程运行完整 agent 循环，应用仅作前端窗口，可后台常驻。功能包括读写并 diff 记录编辑文件、屏幕观察与点击/滑动/输入的自动化（定时/日历/事件触发）、无需 JDK 的 APK 反编译-修改-签名安装、网页转 Markdown 与抓包注入。通过 OpenAI 兼容 API 或 Anthropic 接入模型，agents 用 Markdown 文件定义、技能遵循 SKILL.md 格式。要求已 root 的 Android 13–17（arm64）。目前处于早期开发，尚无发布版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- root 守护进程后台运行 agent 循环，关闭应用不中断
- 屏幕观察+点击/滑动/输入的自动化，支持定时与事件触发
- 无需 JDK 在手机上完成 APK 反编译、smali 编辑、签名安装
- 内置 busybox、ripgrep、apktool、sqlite3 等工具包

## 适用场景

- 在已 root 的手机上让 AI 代为编写和修改脚本
- 用自然语言驱动应用完成自动化操作
- 直接在手机上修补 APK

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A root AI agent that lives on your Android phone.** It edits your scripts, drives your apps and patches APKs — run
> L11: Phone AI apps can chat. HarnessGeek can *act*: it is a Magisk / KernelSU / APatch module whose root daemon runs the
> L44: - Rooted Android 13–17 (API 33–37), arm64-v8a

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/HarnessGeek 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-06 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `101c737ba507` · [字段定义](../../DATASET.md)*
