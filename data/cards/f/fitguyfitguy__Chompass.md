# fitguyfitguy/Chompass

⭐ 20 · Kotlin · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/fitguyfitguy/Chompass) · [官网](https://chompass.app/) · 个人维护

**无广告的隐私优先 AI 卡路里追踪器（Android 与浏览器 PWA）**

面向个人用户的饮食记录应用，支持拍照、语音、条形码和手动输入记录食物，AI 字段流式预览后由用户确认保存。数据本地存储，密钥仅存于设备；支持 Open Food Facts 与 USDA 条码/搜索、体重等身体指标趋势、食谱与保存餐、JSON/Markdown/CSV 导出及可选自托管 WebDAV 同步。基于 Fud AI 修改，GPL-3.0 许可，无广告与分析追踪。Android 上可选用 Gemma 4 端侧模型离线分析食物，需 arm64 与 6GB+ 内存；Coach 聊天仍需云端模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照/语音/条形码/文本多方式 AI 记录，字段流式预览后确认保存
- Android 可选 Gemma 4 端侧推理，无需 API key 且不上传照片文本
- 自带云端密钥（BYOK），密钥加密存储于设备
- Health Connect 双向同步，支持 Gadgetbridge、openScale 等接入

## 适用场景

- 用手机拍照或扫码记录每日饮食与热量
- 在无网络或注重隐私场景下用端侧模型离线分析食物
- 追踪体重、体脂、饮水、咖啡因等身体指标趋势
- 从 Fud AI 迁移已有饮食日记数据

## 场景标签

 · 领域:健康/生活方式追踪

## 证据(README 行号)

> L82: - **AI**: your own cloud key (a free Google AI Studio key is enough for casual use). Progress steps and a live fiel
> L107: On Android, open **Settings → AI & Speech** and choose **On-Device (Private)**. Food logging AI then runs on the p
> L5: Bring your own AI key. On Android you can also run Gemma 4 on-device. No ads, no analytics, no account. Free softwar

## 星数曲线

```mermaid
xychart-beta
    title "fitguyfitguy/Chompass 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20"]
    y-axis "stars" 14 --> 21
    line [15, 16, 17, 18, 19, 20, 20]
```

2026-11-21 15 → 2026-12-20 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `514560336786` · [字段定义](../../DATASET.md)*
