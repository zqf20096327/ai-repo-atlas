# HansenChow/SafeLens

⭐ 47 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/HansenChow/SafeLens) · 个人维护 · 中文 README

**工厂视觉安全监控：禁区闯入与烟火检测告警系统**

容器化的工厂视觉安全监控系统，采用「YOLOv8s+ByteTrack 视觉初筛 + 连续 3 帧 VLM 语义复核」两阶段架构，覆盖禁区闯入/自定义违规识别与火灾烟雾预警两类场景；VLM 确认后自动生成带框抓拍图与 10 秒 H.264 MP4 存证，落库 SQLite 并支持 Webhook 推送。提供 Web 管理看板绘制禁区、热更新违规规则，docker compose 一键编排 mediamtx、yolo-worker、alert-api 三个服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YOLOv8s+ByteTrack 初筛 + 3 帧 VLM 复核的两阶段告警架构
- 自然语言自定义违规规则与多边形禁区热更新（脚底点/身体重叠双模式）
- 告警自动存证：抓拍图 + 10 秒 H.264 MP4 + SQLite 落库 + Webhook 推送
- macOS 开发测试与 Linux+NVIDIA 生产环境迁移路径文档

## 适用场景

- 监控车间禁区人员闯入并自动留证告警
- 自定义违规行为规则（抽烟、玩手机、攀爬等）的视觉巡检
- 工厂火灾烟雾预警并过滤电焊火花等常见误报

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: # SafeLens · 工厂视觉安全监控系统（MVP）
> L7: **SafeLens** 是一套轻量、容器化、可零代码迁移到生产环境的工厂视觉安全监控系统，采用 **「轻量视觉初筛 + 多帧时序 VLM 语义复核」** 两阶段架构，聚焦两类高价值工厂安全场景：
> L9: 1. **禁区人员闯入与自定义违规行为识别**：`YOLOv8s` + `ByteTrack` 目标追踪 + `Shapely` 多边形禁区（支持**脚底点 / 身体重叠**双模式热切换）+ 停留防抖与智能冷却 + 连续 3 帧 V

## 星数曲线

```mermaid
xychart-beta
    title "HansenChow/SafeLens 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-28", "2026-12-30"]
    y-axis "stars" 46 --> 54
    line [53, 48, 47, 47]
```

2026-12-16 53 → 2026-12-30 47（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0130d4a98a8c` · [字段定义](../../DATASET.md)*
