# gabrielkasmi/deeppvmapper

⭐ 45 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/gabrielkasmi/deeppvmapper) · 个人维护

**从法国航拍影像大规模检测屋顶光伏并登记建库的流水线**

面向法国全国屋顶光伏的自动化测绘流水线：读取 IGN BD ORTHO 航拍瓦片，依次执行 InceptionV3 分类筛选含光伏的图块、DeepLabV3 分割生成多边形、基于 LiDAR HD 表面模型测量倾角/方位角并估算装机容量、再经后处理过滤地面电站等，输出 GeoJSON 与 CSV 的安装清单。支持 Docker 或源码运行，可中断续跑；结果全国登记库提供地图浏览、下载与 MCP 自然语言查询服务。推荐 24 GB 显存的 NVIDIA GPU，低显存可切换 CPU 解码。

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

- InceptionV3 分类 + DeepLabV3 分割 + LiDAR 特征化的四步流水线
- 支持中断后续跑，Docker 镜像内含全部依赖
- 全国登记库（1.14M+ 检测）经 MCP 服务器支持自然语言查询
- 提供 BDAPPV 训练数据集与模型权重下载

## 适用场景

- 在航拍影像上批量检测某省的屋顶光伏安装
- 按省份汇总统计光伏装机容量与部署趋势
- 下载全国屋顶光伏登记数据做能源分析
- 通过 MCP 客户端用自然语言查询检测库

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: 1. **The mapping pipeline** — detects PV panels on IGN orthophotos with deep learning and characterizes each instal
> L28: |**Classification**|IGN BD ORTHO tiles (20 cm) are decoded on the GPU (nvJPEG2000, a few seconds per tile; OpenJPEG
> L162: The registry (1.14M+ detections) is exposed as a public **MCP (Model Context Protocol) server** over Streamable HT

## 星数曲线

```mermaid
xychart-beta
    title "gabrielkasmi/deeppvmapper 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 39 --> 46
    line [40, 41, 43, 44, 45, 45]
```

2026-12-03 40 → 2027-01-02 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `10332ae6d9dd` · [字段定义](../../DATASET.md)*
