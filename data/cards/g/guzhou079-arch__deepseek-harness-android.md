# guzhou079-arch/deepseek-harness-android

⭐ 163 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/guzhou079-arch/deepseek-harness-android) · [官网](https://github.com/guzhou079-arch/deepseek-harness-android/releases) · 个人维护 · 中文 README

**把 DeepSeek Harness 打包成免 Termux 的安卓 APK**

个人制作的 DeepSeek Harness 安卓移植增强版：在上游安卓壳骨架（WebView+Service）之上打 25 条适配补丁。装完填 API Key 即可聊天，提供无障碍读屏/点按/输入、虚拟屏内操作其他 App、通知读取、定时任务，27 款技能随包。特色是能在手机内自建构建链（proot+Alpine+OpenJDK 17）给自己出包、签名、发版。需 Android 8.0+，仅可从本仓库 Releases 更新（签名冲突会导致覆盖安装失败）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无障碍读屏/点击/输入与虚拟屏操作，AI 在虚拟屏干活不占主屏
- 27 款技能随包（本地 RAG、Office 批处理、网页抓取、深度调研等）
- 手机内完整自建构建链：javac→d8→重打包→签名→发版
- 悬浮球/桌宠显示账户余额与消耗、峰谷提醒

## 适用场景

- 手机上直接跑 AI 助手做自动化操作与文档处理
- 不用电脑在手机上构建和发布自己的 APK
- 需要 AI 在后台虚拟屏操作其他 App 的场景

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **DeepSeek Harness 装进安卓：一个 APK，不用 Termux、不用 root、不用电脑。**
> L19: 装完填个 API Key 就能聊：能读屏、点按、输入、在虚拟屏里操作别的 App，能跑定时任务，27 款技能随包。

## 星数曲线

```mermaid
xychart-beta
    title "guzhou079-arch/deepseek-harness-android 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 130 --> 166
    line [133, 134, 135, 136, 138, 139, 140, 141, 145, 146, 148, 149, 150, 152, 156, 158, 159, 161, 163, 163]
```

2026-12-04 133 → 2027-01-02 163（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `90b91e7cdd6a` · [字段定义](../../DATASET.md)*
