# fufufukakaka/pokemon_champions_battle_logger

⭐ 65 · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/fufufukakaka/pokemon_champions_battle_logger) · [官网](https://fufufukakaka.github.io/pokemon_champions_battle_logger/) · 个人维护

**自动录制并解析宝可梦 Champions 对战数据、生成复盘分析的桌面工具**

面向宝可梦 Champions 玩家的对战记录与分析桌面应用：Live Scan 通过 OBS 虚拟摄像头在实战中记录回合、HP 与场上宝可梦；也可对 YouTube URL 或本地视频做对战检测、宝可梦识别、招式解析与胜负判定，支持手机横屏录像并自动判定分辨率与画面比例。功能覆盖单打/双打日志、选出统计、伤害计算、OBS 直播叠层、分析仪表盘，以及基于对战日志与 Gemini/OpenAI/Anthropic 对话的 AI 复盘。对战数据本地保存，COMMA 评估、再战与练习场需联网并请求其服务器；个人使用免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live Scan 经 OBS 虚拟摄像头实时记录回合、HP 与场上宝可梦
- 视频解析：对战检测、宝可梦识别、招式解析与胜负判定，自动判定分辨率与画面比例
- AI 试合复盘：结合对战日志、选出统计与局面解析与 Gemini/OpenAI/Anthropic 对话
- COMMA（自我对战学习的 AI）提供评估值、选手与练习场（测试版，需联网）

## 适用场景

- 打完宝可梦 Champions 对战后回看胜率、选出与 KO 统计
- 直播时在 OBS 画面上叠加对手阵容与当日战绩
- 用手机横屏录下对战并自动生成解析结果
- 与 AI 对话复盘单局的对局思路与相性

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L15: - **Live Scan** — OBS Virtual Camera の映像を読み取り、対戦中にターン・HP・場のポケモンを記録します
> L16: - **録画解析** — YouTube URL またはローカル動画ファイルから、バトル検出・ポケモン認識・技解析・勝敗判定を行います。Android / iPhoneで直接録画した横長動画も、解像度と画面比率を自動判定して解析で
> L21: - **AI試合振り返り** — 対戦ログ、採用統計、相性、ダメージ計算、局面解析を参照しながら、Gemini / OpenAI / Anthropic と会話して一戦を振り返れます。利用するプロバイダーのAPIキーが必要で、AP

## 星数曲线

```mermaid
xychart-beta
    title "fufufukakaka/pokemon_champions_battle_logger 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 66
    line [54, 55, 57, 58, 59, 60, 61, 60, 61, 62, 63, 64, 65, 65]
```

2026-11-19 54 → 2026-12-18 65（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ee5f865347de` · [字段定义](../../DATASET.md)*
