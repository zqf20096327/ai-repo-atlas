# zhubowen-bot/Guncat-Work-for-hmos

⭐ 28 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/zhubowen-bot/Guncat-Work-for-hmos) · [官网](https://appgallery.huawei.com/apptest/955nTWBlvx0) · 个人维护 · 中文 README

**鸿蒙手机上的端侧 AI 工作台：Agent Loop 加 shell/Python 沙箱**

以 ArkTS/ArkUI 构建的鸿蒙原生应用，提供两类形态：交互模式（一句话生成可操作原生界面）与工作模式（多轮工具循环的 Agent，端侧执行长程任务）。核心机制包括：由 HarmonyOS 原生 .so 构成的 shell 执行核（mksh/toybox/git/ssh/node 等，无虚拟机）、编译为 .so 的进程内 CPython 3.12（numpy/pandas/scipy/matplotlib 离线随包）、49 个内置工具与 47 个技能、Office Studio 端侧生成 PPT/Word/Excel。应用不内置大模型，需用户自行配置 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 shell：命令为 HarmonyOS .so，由 IEC 执行核 fork 直跑，不经虚拟机
- CPython 3.12 编为 .so 进程内直跑，numpy/pandas/scipy/matplotlib 离线可用
- 49 个内置工具 + 47 个技能的端侧 Agent Loop，产物落沙箱工作区
- 端侧生成可编辑 PPT/Word/Excel，附预览与自检报告

## 适用场景

- 在鸿蒙手机上用自然语言驱动 shell 与 Python 完成数据处理任务
- 端侧生成 PPT/Word/Excel/SVG 交付物
- 配置自有 API 后进行多轮工具循环的长程 Agent 任务

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **鸿蒙手机上的原生 AI 工作台** —— 用 ArkTS / ArkUI 从零构建，非套壳。**鸿蒙手机可用，不止鸿蒙电脑**：**原生 `shell`**（mksh + toybox/libarchive/git/ssh/no
> L36: - 🧠 **端侧 AgentLoop**：49 个内置工具 + 47 个技能，多轮工具循环、子代理并行派发、定时提醒 / 自主目标 / 会话事件检索、自动载入项目约定、压缩时保留用户原话——长程任务在手机上自己跑完，产物落在沙箱工
> L49: 两者共用同一套端侧执行环境：`shell`、原生 CPython、本地 Office 生成器，全部在机内完成，不依赖远程执行服务。

## 星数曲线

```mermaid
xychart-beta
    title "zhubowen-bot/Guncat-Work-for-hmos 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-17", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 29
    line [20, 22, 23, 24, 25, 26, 28, 28]
```

2026-12-02 20 → 2027-01-01 28（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3d21e6619571` · [字段定义](../../DATASET.md)*
