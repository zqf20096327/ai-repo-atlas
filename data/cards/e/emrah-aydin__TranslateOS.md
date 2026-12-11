# emrah-aydin/TranslateOS

⭐ 6 · JavaScript · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/emrah-aydin/TranslateOS) · 个人维护

**给 PS5 玩家在 LG 电视上实时叠加土耳其语游戏字幕**

运行在 LG webOS 智能电视上的实时游戏字幕翻译应用：后台服务以每秒约 2–3 帧读取 PS5 经 HDMI 输入的画面，检测字幕区域变化后调用 Google Gemini 在单次请求中完成识别与土耳其语翻译，并将译文覆盖显示在原英文字幕上方。翻译经 TranslateOS 服务器中转，无需用户配置 API 密钥；用户也可通过遥控器蓝键输入自己的 Gemini 密钥获得每日无限制使用。提供共享翻译记忆（同一句子跨玩家复用），已测试电视型号列表以用户报告扩充。Windows/macOS 提供安装程序，电视端通过开发者模式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字幕区域检测与 Gemini 单次请求同时完成识别和翻译
- 无需电脑、摄像头或采集卡，全部在电视内运行
- 共享翻译记忆：一名玩家翻译的句子即时共享给所有人
- 无密钥模式（每日限额）或自备 Gemini 密钥两种使用方式

## 适用场景

- 在 PS5 上玩 GTA 5 等英文字幕游戏时读取土耳其语字幕
- 不购买英文字幕更新的情况下理解游戏对白
- 为其他带英文字幕的 PS5 游戏测试字幕翻译

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: **TranslateOS**, LG webOS akıllı televizyonda çalışan, yapay zekâ destekli bir **gerçek zamanlı oyun altyazı çevirme
> L35: - 🧠 **Yapay zekâ ile okuma ve çeviri.** Altyazı bölgesi Google Gemini'ye gider; model tek istekte hem okur hem çevi

## 星数曲线

```mermaid
xychart-beta
    title "emrah-aydin/TranslateOS 星数(近 4 点)"
    x-axis ["2026-11-15", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-11-15 3 → 2026-12-11 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1a462e15d7c3` · [字段定义](../../DATASET.md)*
