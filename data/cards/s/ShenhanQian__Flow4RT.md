# ShenhanQian/Flow4RT

⭐ 22 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/ShenhanQian/Flow4RT) · [官网](https://shenhanqian.github.io/flow4rt) · 组织维护

**从单目视频一次前向重建动态场景并追踪 3D 点的模型**

Flow4RT 的官方实现仓库：输入单目视频，单次前向预测每个视角的局部点图、目标视角的位移点图与刚性图，经刚性加权对齐恢复相机运动、场景重建与世界坐标系下的 3D 点轨迹。以 Python 包形式提供，含命令行演示、Gradio 风格网页界面（上传最多 64 帧）、离线自包含的 4D 可视化 viewer，以及 WorldTrack 与视频深度/位姿的评测基准脚本。权重从 Hugging Face 下载；代码采用 CC BY-NC-SA 4.0 非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向从单目视频输出深度、相机位姿、世界空间点图与首帧像素的 3D 轨迹
- 离线自包含 viewer.html 支持 4D 回放、轨迹与相机查看
- 提供 WorldTrack、视频深度/位姿、运行效率三类基准评测脚本
- 提供 Python API（load_model/predict）与网页界面上传视频（≤64 帧）

## 适用场景

- 对单目视频做动态场景 4D 重建与点轨迹追踪
- 在 WorldTrack 等基准上复现并对比评测结果
- 浏览器中交互式查看重建与追踪结果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L15: Flow4RT reconstructs dynamic scenes and tracks their points in world space from a monocular video in
> L23: flow4rt/                 the method (importable package)

## 星数曲线

```mermaid
xychart-beta
    title "ShenhanQian/Flow4RT 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5 --> 23
    line [6, 12, 13, 15, 16, 17, 18, 21, 22, 22]
```

2026-12-02 6 → 2026-12-23 22（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0ee57b4abe44` · [字段定义](../../DATASET.md)*
