# akhileshchandaluri/Tara

⭐ 19 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/akhileshchandaluri/Tara) · [官网](https://akhileshchandaluri.github.io/Tara/) · 个人维护

**Android 端开源语音助手，代用户操作手机应用**

Tara 是一个免费的 Android 开源语音助手：听取用户一句自然语言后，代为打开、点击、输入、滚动应用，如订票、发消息、设置手机。关键机制：语音在应用内离线识别、两个小型设备端模型分别解析意图与定位屏幕按钮、读取屏幕截图操控无障碍接口不可见的应用、按词回放执行进度。限制：从不输入密码、不进入银行与支付应用，付费按钮前停止；高级问答与绘图需连接 FreeAI 密钥。支持 Android 9+，APK 约需 113 MB 空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音在应用内离线识别，声音数据不离开手机
- 两个设备端小模型分别做意图解析与屏幕按钮定位
- 通过读取屏幕画面操控任何新装应用，无需预适配
- 执行中可随时改口、暂停、回退或接管

## 适用场景

- 用一句话订电影票、打车、点外卖
- 给父母长辈演示如何开启某项设置
- 批量比价商品并到价提醒
- 离线场景下语音控制手机功能

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Tara is a free, open-source voice assistant for Android that uses your apps for you.
> L145: - **She has two small models of her own for thinking.** One finds the wishes in a sentence, whatever the wording. 

## 星数曲线

```mermaid
xychart-beta
    title "akhileshchandaluri/Tara 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 20
    line [4, 6, 16, 19, 19]
```

2026-12-27 4 → 2027-01-01 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fb8ceee1766e` · [字段定义](../../DATASET.md)*
