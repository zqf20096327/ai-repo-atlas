# chongyangzhang92-hub/codex-go

⭐ 141 · Kotlin · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/chongyangzhang92-hub/codex-go) · [官网](https://solnext.app/) · 个人维护 · 中文 README

**在 Android 手机上本地运行 Codex CLI 并内置虚拟屏引擎**

将 Codex CLI 移植到 Android 手机本地运行的工具，内置可在设备上运行的虚拟屏引擎，无需电脑或云端虚拟机。用户描述任务后，由系统决定使用命令行还是打开虚拟屏上的应用；支持最多四个虚拟屏并行操作，提供 /screens、/status、/hub、/recall 等命令管理任务与记忆，附带 17 个个人助理工具、12 个技能模板、圈搜识图、Mac 屏幕镜像等功能。模型由用户自选，可能需要联网与 API key；与 OpenAI 无关联，由个人独立发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Codex CLI 与虚拟屏引擎在手机本地运行，无需 PC 或云 VM
- 兼容手机上最多四个虚拟屏可并行或串行执行任务
- 通过 CC Switch 或兼容 Chat Completions 端点接入自选模型
- 17 个个人助理工具与 12 个技能模板，支持定时/事件触发自动化

## 适用场景

- 在手机上比较多个电商店铺的商品价格与保修条款并生成表格
- 在虚拟屏上并行运行多个应用工作流，同时可手动接管其中一屏
- 拍照圈选物体后本地提取线索并搜索识别
- 录制会议、提取要点并起草跟进邮件

## 场景标签

`GUI 自动化` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Bring Codex to your phone — with a built-in on-device Skydive-class virtual-screen engine (no PC, no cloud VM).**
> L55: Codex CLI runs directly on your Android phone. Describe a task and codex go decides when to use the command line an
> L61: **What runs on the phone?** The CLI and virtual screens run locally without a computer. You choose a model provider

## 星数曲线

```mermaid
xychart-beta
    title "chongyangzhang92-hub/codex-go 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 135 --> 142
    line [136, 137, 141]
```

2026-12-18 136 → 2026-12-21 141（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2ed80da05bb7` · [字段定义](../../DATASET.md)*
