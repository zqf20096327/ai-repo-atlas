# fufufukakaka/pokemon_champions_battle_logger

⭐ 66 · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/fufufukakaka/pokemon_champions_battle_logger) · [官网](https://fufufukakaka.github.io/pokemon_champions_battle_logger/) · 个人维护 · 中文 README

**自动记录并解析宝可梦 Champions 对战的桌面工具**

面向宝可梦 Champions 玩家的对战记录工具：通过 OBS 虚拟摄像头或录屏/手机横屏视频，自动检测对战、记录回合/HP/场上宝可梦、识别招式并判定胜负；支持单打与双打的对战日志、选派统计与对手阵容分析，提供分析仪表盘、AI 复盘对话（需 Gemini/OpenAI/Anthropic API key）以及自对弈学习的 AI（COMMA）评分、重战与练习场。数据本地保存，提供 Windows/macOS/Linux 安装包，仅限个人非商用使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live Scan 通过 OBS 虚拟摄像头实时记录回合、HP 与场上宝可梦
- 支持 YouTube URL / 本地视频的录像解析（对战检测、宝可梦识别、招式解析、胜负判定）
- AI 复盘可对话 Gemini / OpenAI / Anthropic，需自备 API key
- 自对弈学习 AI（COMMA）提供局面评分、重战与练习场

## 适用场景

- 直播时叠加 overlay 显示对手阵容与战绩
- 赛后用仪表盘复盘胜率与选派统计
- 用手机或 Switch 录像自动生成对战日志
- 与 COMMA 练习场对练单打/双打

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11:  ポケモンチャンピオンズの対戦を、ライブ中または録画から自動で記録・解析するツールです。
> L22: - **COMMA の評価（ベータ）** — シングルとダブルの対戦で、選出直後と自分の判断ごとの評価値、COMMA が選ぶ手、COMMA の選出を確認できます。COMMA は自己対戦で学習した AI です。評価値は「ここから C

## 星数曲线

```mermaid
xychart-beta
    title "fufufukakaka/pokemon_champions_battle_logger 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 53 --> 67
    line [54, 55, 57, 58, 59, 60, 61, 60, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-21 54 → 2026-12-20 66（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fda572ec18f7` · [字段定义](../../DATASET.md)*
