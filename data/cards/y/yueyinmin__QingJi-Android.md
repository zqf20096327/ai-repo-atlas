# yueyinmin/QingJi-Android

⭐ 15 · Kotlin · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/yueyinmin/QingJi-Android) · [官网](https://github.com/yueyinmin/QingJi-Android/releases/latest) · 个人维护 · 中文 README

**纯本地的 Android 饮食/训练/自律记录 App，AI 用自己的 Key**

无账号、无服务器的 Android 健康记录应用，覆盖饮食、体重、饮水、运动、断食、训练、日记与自律八个模块，数据存本地 SQLite，换机靠导出 ZIP 备份包。AI 部分：拍照/语音/文字描述经用户自配的服务商 Key 生成候选卡，逐条确认后才写入本地库，未确认不计入统计；内置 DeepSeek、通义千问、Kimi、智谱、硅基流动、豆包、OpenAI 七家预设及自定义 OpenAI 兼容接口。不配 Key 也能用 654 条本地食物库完成记录流程。技术栈为 Kotlin + Jetpack Compose + Room，GPL-3.0 开源，仅 Android 8.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照/语音/文字生成候选卡，确认后才写入本地数据库，AI 结果先与本地食物库比对校正
- 内置七家 AI 服务商预设 + 自定义 OpenAI 兼容接口，Key 硬件加密单独存储
- 数据只在本机：SQLite 存储、ZIP V2 备份导出（SHA-256 校验）、系统云备份关闭
- 654 条本地食物库与 302 个训练动作，不配 AI Key 也可完整使用

## 适用场景

- 记录每餐饮食热量与营养而不上传数据到云端
- 断食计时与训练计划打卡
- 用自己配置的 AI 服务商做拍照识别食物并手动确认记录

## 场景标签

`目标检测` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: 一款纯本地的 Android 饮食与训练记录 App：无账号、无服务器、不卖会员。AI 用你自己的 Key，只生成候选卡，你确认后才写入本地数据库。
> L26: - **AI 用你自己的 Key**：照片直接发给你选的服务商，轻记不中转、不代付、不留副本。不配 Key 也能用，654 条本地食物库 + 手动录入覆盖同样的记录流程。
> L55: 3. **想用 AI，先配 Key**：「设置 → 设备与数据 → AI 服务配置」，内置 DeepSeek、通义千问、Kimi、智谱、硅基流动、豆包、OpenAI 七家预设 + 自定义 OpenAI 兼容接口。Key 用硬件加密

## 星数曲线

```mermaid
xychart-beta
    title "yueyinmin/QingJi-Android 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 16
    line [6, 7, 8, 11, 15, 15]
```

2026-12-17 6 → 2027-01-01 15（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f7508ed7f8a7` · [字段定义](../../DATASET.md)*
