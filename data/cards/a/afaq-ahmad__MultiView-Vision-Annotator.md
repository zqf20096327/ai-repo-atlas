# afaq-ahmad/MultiView-Vision-Annotator

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/afaq-ahmad/MultiView-Vision-Annotator) · 个人维护

**给 CV 工程师的本地多相机跟踪标注工具**

面向计算机视觉工程师与标注员的开源标注工具：将检测/跟踪模型的预测导入为可修订数据集，在同步多相机时间线上校正边界框、合并与重指派局部 ID、跨相机链接全局身份，并标记遮挡状态与帧审核进度。导出带同步偏移与 SHA-256 校验的可移植 JSON，供训练与评估管线使用。本地优先运行，标注过程无需云端上传或模型下载；不重建 3D 坐标，静态图片需先转为有序帧序列。提供 Windows 安装包与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单相机与同步多相机会话标注，支持帧跳过与时间偏移
- 局部 ID 的范围重指派与跨相机全局身份链接
- 标注统计、覆盖检查与批量删除（带预览确认与撤销）
- 可移植 JSON 导出/导入，支持跨机器恢复会话

## 适用场景

- 为足球、篮球等多机位运动录像校正跟踪预测
- 行人跟踪数据的边界框与身份审核
- 将修正后的标注接入训练与评估管线

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L16: MVA helps computer-vision engineers and annotators turn detector/tracker predictions into reviewable datasets witho
> L28: |Local-first workflow|Original videos and annotations stay on your machine. No cloud upload or model download is re
> L46: Prerequisites: Python 3.12 x64, a modern Chromium-based browser and enough local SSD space. Packaged Windows builds

## 星数曲线

```mermaid
xychart-beta
    title "afaq-ahmad/MultiView-Vision-Annotator 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d0f4fee7c000` · [字段定义](../../DATASET.md)*
