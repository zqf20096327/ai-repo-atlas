# Prototypr/ai-music-classifier

⭐ 15 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Prototypr/ai-music-classifier) · [官网](https://soullessmusic.com) · 组织维护

**开源 AI 音乐检测 API：30 秒预览判定人工/AI 及生成器版本**

soullessmusic.com 背后的开源分类器，以 FastAPI 服务形式提供：传入音频 URL（30 秒商店预览即可），返回 Human / Processed-AI / Pure-AI 三类判定、各检测器信号，以及对生成器的开放集猜测（Suno v2–v5.5、Udio）。核心机制为四个检测器（SONICS 谱图 transformer、Vocoder fakeprint ONNX、Genuinote CNN、元数据扫描）经 corroborating noisy-OR 规则融合，SONICS 单独不能判定 AI；另带基于 PCA+逻辑回归的版本归因头。CPU-only 运行，首次启动需下载约 2.9 GB SONICS 权重，其后完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个检测器以 corroboration-aware noisy-OR 融合，SONICS 单独判定被限制在 0.20
- 版本归因头输出生成器/版本（Suno v2–v5.5、Udio），低置信返回 uncertain
- 提供 POST /classify API 与 docker compose 或 pip/uvicorn 两种运行方式
- 预览流式评分后即删除，不上传第三方，音频不存储不训练

## 适用场景

- 音乐平台或乐评人批量核查歌曲是否为 AI 生成
- 需要区分 AI 曲目出自 Suno 还是 Udio 的归因分析
- 在本地/自有硬件上私有化部署检测服务，不外发音频

## 场景标签

 · 领域:音频/AI 生成内容检测

## 证据(README 行号)

> L4: "Is this song AI?" detector. A small FastAPI service: give it an audio URL
> L5: (a 30-second store preview is enough), it returns a **Human / Processed-AI /
> L6: Pure-AI** verdict, per-detector signals, and an open-set guess at which

## 星数曲线

```mermaid
xychart-beta
    title "Prototypr/ai-music-classifier 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-03 12 → 2027-01-01 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4de84e2583e9` · [字段定义](../../DATASET.md)*
