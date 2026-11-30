# fufufukakaka/pokemon_champions_battle_logger

⭐ 60 · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/fufufukakaka/pokemon_champions_battle_logger) · [官网](https://fufufukakaka.github.io/pokemon_champions_battle_logger/) · 个人维护

**宝可梦冠军对战自动记录与解析工具**

面向宝可梦冠军（Pokemon Champions）玩家的对战记录工具：Live Scan 通过 OBS 虚拟摄像头实时记录回合、HP 与场上宝可梦；录像解析支持 YouTube URL 或本地视频，执行对战检测、宝可梦识别、招式解析与胜负判定，兼容手机横屏录制。支持单打/双打日志、对手队伍统计、伤害计算、分析仪表盘。AI 复盘功能需调用 Gemini / OpenAI / Anthropic API（需 API key）。本地分发的应用数据保存在本地，COMMA 相关功能需联网连接其服务器。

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

- OBS 虚拟摄像头实时对战扫描与录像解析（含 YouTube URL）
- 单打/双打对战日志、选出统计与对手队伍分析
- AI 比赛复盘：结合对战日志与统计与 Gemini / OpenAI / Anthropic 会话
- 自对战学习 AI「COMMA」提供局面评估与练习模式

## 适用场景

- 对战中查看对手高概率队伍与历史对战记录
- 赛后复盘胜率、选出与 KO 统计
- 让 AI 基于对战日志分析一局的得失

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: - **Live Scan** — OBS Virtual Camera の映像を読み取り、対戦中にターン・HP・場のポケモンを記録します
> L16: - **録画解析** — YouTube URL またはローカル動画ファイルから、バトル検出・ポケモン認識・技解析・勝敗判定を行います。Android / iPhoneで直接録画した横長動画も、解像度と画面比率を自動判定して解析で
> L20: - **AI試合振り返り** — 対戦ログ、採用統計、相性、ダメージ計算、局面解析を参照しながら、Gemini / OpenAI / Anthropic と会話して一戦を振り返れます。利用するプロバイダーのAPIキーが必要で、AP

## 星数曲线

```mermaid
xychart-beta
    title "fufufukakaka/pokemon_champions_battle_logger 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 48 --> 61
    line [49, 50, 49, 53, 54, 55, 57, 58, 59, 60]
```

2026-10-28 49 → 2026-11-30 60（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9c4891f208ed` · [字段定义](../../DATASET.md)*
