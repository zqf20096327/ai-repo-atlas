# bombarocket/fraxtok

⭐ 3 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bombarocket/fraxtok) · [官网](https://www.tiktok.com/@fraspix1) · 个人维护

**跳过 TikTok 视频内嵌广告的修改版 APK**

基于 TikTok You 5.2 模组重打包的 TikTok 47.9.3 修改版，含 dev.aiskip 模块：识别视频内部口播广告、弹窗横幅（VPN、赌博、Telegram 机器人等类别）并在进度条标注后跳过。三种检测模式：无 key 本地模式用 TikTok 字幕 + Vosk 语音识别 + Tesseract OCR；Gemini 与 OpenRouter 云端模式由用户自行填 key。保留基础模组的隐私聊天、浏览历史、订阅者变动等功能，移除原模组的服务器与捐赠链接。Android 8.0+ arm64 设备安装 release APK 使用；README 提示修改客户端违反 TikTok 规则，可能有限制账号的风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测视频内部口播广告与弹窗横幅并自动跳过
- 本地模式用 Vosk 语音识别与 Tesseract OCR，视频不外发
- Gemini/OpenRouter 云端检测，额度耗尽自动回退本地
- 保留隐私聊天、浏览历史、订阅者核对等模组功能

## 适用场景

- 刷 TikTok 时自动跳过作者植入的推广片段
- 不想把视频数据发到云端时用本地识别模式
- 查看粉丝变动与聊天统计等 TikTok 未提供的信息

## 场景标签

 · 领域:移动应用/内容工具

## 证据(README 行号)

> L5: FraxTok — сборка TikTok 47.9.3 на основе мода TikTok You 5.2 с модулем `dev.aiskip`. Находит рекламные вставки внутр
> L35: **Без ключа** — работает сразу после установки. Мод берёт субтитры TikTok, а где их нет, распознаёт речь (Vosk) и ч

## 星数曲线

```mermaid
xychart-beta
    title "bombarocket/fraxtok 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3f659285ec15` · [字段定义](../../DATASET.md)*
