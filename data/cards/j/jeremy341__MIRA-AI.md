# jeremy341/MIRA-AI

⭐ 16 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jeremy341/MIRA-AI) · [官网](mira-vision.vercel.app) · 个人维护

**垃圾检测可复现流水线：YOLO11n 识别五类废弃物**

个人科研项目的垃圾检测流水线，用普通摄像头区分玻璃、金属、纸、塑料与其他垃圾，检测器与本地仪表盘已可用，分拣机械臂部分为模拟器，不控制物理分拣设备。基于 Ultralytics YOLO 检测器，提供 PyPI 包（含打包权重）、CLI（live/detect/benchmark/models/pull）、本地 Web 仪表盘（摄像头/静态图检测、会话历史、CSV/JSON 导出、HTML 报告、批量处理与同图模型对比），支持 ONNX/TFLite 导出与 YOLO 格式数据集上的基准评测，明确区分验证集分数与真实场景表现的局限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PyPI 包内置 EXP-014/018/019 权重，无需单独下载即可运行演示
- 本地仪表盘支持摄像头实时检测、视频/图片批量与同图模型对比
- CLI 基准工具显式指定数据集 split，缺 split/标签即中止以防止数据泄漏
- 支持 ONNX/TFLite 导出与自定义数据训练工作流

## 适用场景

- 用摄像头对垃圾进行材料分类检测
- 在自有 YOLO 格式数据集上对比多个检测模型
- 训练自定义垃圾检测权重并导出 ONNX/TFLite

## 场景标签

`目标检测` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: I started MIRA to see if an ordinary camera could tell glass, metal, paper, plastic and trash apart well enough to f
> L19: mira live --model mira_exp014.pt
> L69: The current source uses the same Ultralytics detector for first-party benchmarks and the live/still workflows, with

## 星数曲线

```mermaid
xychart-beta
    title "jeremy341/MIRA-AI 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-15", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 17
    line [12, 13, 14, 15, 16, 16]
```

2026-12-03 12 → 2027-01-02 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7f91f6a53754` · [字段定义](../../DATASET.md)*
