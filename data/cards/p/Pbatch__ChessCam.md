# Pbatch/ChessCam

⭐ 279 · TypeScript · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/Pbatch/ChessCam) · [官网](https://www.chesscam.net) · 组织维护

**用手机摄像头实时记录对局并上传 PGN 到 Lichess**

以浏览器应用形式运行的象棋对局记录工具：将手机摄像头对准实体棋盘，逐手识别棋步并生成 PGN，可将棋谱导出或上传到 Lichess，还支持在真实棋盘上玩 Lichess 对局、边下边直播到 Lichess。识别模型为 MobileNetV4 编码器加 transformer 解码器（基于 ChessQueries 论文，64 个方格查询），发布在 Hugging Face；追踪器用束搜索将读盘结果转为棋步，npm 包 @chesscam/recorder 发布。首次访问后可离线运行。项目处于活跃开发期，通过 Discord 接收问题反馈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 摄像头实时读盘，对局过程逐手记录为棋步
- 视频转 PGN，可导出或上传 Lichess
- 基于 64 方格查询的 MobileNetV4+transformer 读盘模型，发布于 Hugging Face
- 浏览器内运行，首次访问后可离线使用

## 适用场景

- 下实体棋时自动记录完整棋谱
- 把线下对局同步到 Lichess 或做直播转播
- 在真实棋盘上玩 Lichess 线上对局

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L20: * **Record**: point your camera at the board and the moves are recorded as you play
> L31: The model is a MobileNetV4 encoder with a transformer decoder based on
> L32: ChessQueries (paper), which reads

## 星数曲线

```mermaid
xychart-beta
    title "Pbatch/ChessCam 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 269 --> 280
    line [271, 270, 271, 272, 273, 274, 275, 276, 277, 278, 279, 279]
```

2026-11-21 271 → 2026-12-20 279（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `20524bb1e38b` · [字段定义](../../DATASET.md)*
