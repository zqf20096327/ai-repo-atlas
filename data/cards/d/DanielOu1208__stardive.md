# DanielOu1208/stardive

⭐ 1,000 · Swift · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/DanielOu1208/stardive) · 个人维护

**在 iPhone 上实时运行的语音驱动手机操作 agent**

Stardive 是一款运行在 iPhone 上的语音 agent：用户说出指令后，它通过截图与屏幕元素列表让视觉模型生成 `tap`/`type`/`open` 等动作行，并流式执行，配合 Dynamic Island 显示状态。动作模型经 OpenRouter 接入，语音输入可选 Soniox、Apple Speech 或 OpenRouter 转录模型。发送、支付、删除等高风险动作默认有 3 秒取消倒计时。安装需自签 IPA 或用 Mac + Xcode 从源码构建，并需 OpenRouter API key，标注为实验性项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 流式动作行边生成边执行，首个动作延迟 0.3-0.5 秒（iPhone 15 Pro Max 实测数据）
- 发送/支付/删除类动作默认 3 秒取消倒计时
- 无 Stardive 账号，API key 存于 iPhone Keychain
- 语音输入可在 Soniox、Apple Speech 与 OpenRouter 转录模型间切换

## 适用场景

- 动动嘴让手机跨应用完成点击、输入、滑动操作
- 需要随时语音打断或改指令的免手操作场景
- 在风险操作前保留取消窗口的自动化控制

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Stardive is a voice agent that runs on your iPhone. Tell it what you want to do and it taps, types and swipes acros
> L143: The speech recognizer turns your voice into instructions. The loop reads the screen through the runner (a screensh

## 星数曲线

```mermaid
xychart-beta
    title "DanielOu1208/stardive 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 150 --> 1064
    line [226, 368, 511, 564, 620, 696, 774, 821, 858, 889, 915, 970, 979, 988, 988]
```

2026-12-18 226 → 2027-01-02 988（+762）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7a44c839aac2` · [字段定义](../../DATASET.md)*
