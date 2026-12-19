# gabrielkasmi/deeppvmapper

⭐ 43 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gabrielkasmi/deeppvmapper) · 个人维护

**对法国全国航拍影像检测屋顶光伏并生成装机数据库**

从 IGN BD ORTHO 航拍瓦片出发的四步流水线：InceptionV3 分类标记含光伏板的图块、DeepLabV3 分割生成多边形、pypvroof 基于 LiDAR 高程模型测量倾角与方位角并估算装机容量（kWp）、后处理过滤地面电站并保留屋顶/停车棚设施。输入数据由 run.sh 下载，模型权重从 Hugging Face 固定版本拉取；支持 Docker 或 Ubuntu 源码运行，中断后可续跑。结果提供交互地图浏览、DOI 数据集下载，并通过公共 MCP 服务器支持自然语言查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- InceptionV3 分类 + DeepLabV3 分割 + LiDAR 特征化的四步检测流水线
- 输出 GeoJSON/CSV：面积、倾角、方位角、kWp 等逐设施属性
- 全国 1.14M+ 检测结果经公共 MCP 服务器供 MCP 客户端自然语言查询
- 任务可中断续跑，支持按省批量运行与分阶段计时

## 适用场景

- 批量检测某省航拍影像中的屋顶光伏设施
- 按部门汇总光伏装机容量并跟踪逐年部署
- 无需编码地在地图上浏览和核对检测结果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: Mapping of rooftop photovoltaic installations in France from aerial imagery. This repository holds two things:
> L13: 1. **The mapping pipeline** — detects PV panels on IGN orthophotos with deep learning and characterizes each instal
> L162: The registry (1.14M+ detections) is exposed as a public **MCP (Model Context Protocol) server** over Streamable HT

## 星数曲线

```mermaid
xychart-beta
    title "gabrielkasmi/deeppvmapper 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 43, 43]
```

2026-11-20 39 → 2026-12-19 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ee35ef112749` · [字段定义](../../DATASET.md)*
