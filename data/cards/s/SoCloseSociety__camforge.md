# SoCloseSociety/camforge

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-07-07 · [GitHub](https://github.com/SoCloseSociety/camforge) · 组织维护

**自托管公共摄像头地图平台，本地 AI 视觉分析画面**

自托管平台，将全球 7,000+ 公共交通/天气/旅游摄像头聚合成可地理搜索的目录，经自有 MediaMTX 中继播放实时流（去除音频），并对任意画面运行本地 Ollama 视觉中继，输出结构化 JSON（描述、物体计数、场景、警报级别、自然语言问答）。附带仅限授权范围的防御性 OSINT 暴露监测（Shodan 元数据）与协调披露流程。技术栈为 Next.js + PostGIS + MediaMTX，要求 Node 22、Docker，本地 AI 需 Ollama（默认 qwen2.5vl:3b，适配 12GB GPU）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先的 Ollama 视觉中继，输出结构化 JSON（caption/objects/alert_level/scene/answer）
- 7,000+ 公共摄像头的 MapLibre 地图与多画面墙，支持 bbox/半径地理搜索
- MediaMTX 按需 HLS 中继，可选 WebRTC/WHEP，音频剥离
- 授权限定的 Shodan 元数据 OSINT 与协调披露状态机

## 适用场景

- 在世界地图上搜索并观看全球公共交通/天气摄像头
- 用本地 GPU 对摄像头画面做结构化描述与场景问答
- 盘点自有网络设备的暴露面并跟踪披露流程
- 以连接器形式接入新的公共摄像头数据源

## 场景标签

`网络安全` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L3:  A self-hosted, global public-camera intelligence platform.
> L17: **structured AI vision relay** over any frame -- captions, object counts, scene, alert level, and
> L56: - 🤖 **Local-first AI vision relay** -- **Ollama-first** (runs on your GPU, no cloud key) with a **Claude** vision f

## 星数曲线

```mermaid
xychart-beta
    title "SoCloseSociety/camforge 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-15 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `44fd20d6e1e6` · [字段定义](../../DATASET.md)*
