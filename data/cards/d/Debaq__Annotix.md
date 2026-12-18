# Debaq/Annotix

⭐ 10 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Debaq/Annotix) · [官网](https://www.preprints.org/manuscript/202604.0919) · 组织维护

**本地离线的桌面 ML 数据标注、训练与协作平台**

基于 Tauri 2 + React 19 + Rust 的开源桌面平台，覆盖图像、视频、音频、时间序列与表格数据的标注，支持 BBox/OBB/Mask/Polygon 等 7 种标注工具与 SAM 本地 ONNX 辅助分割；内置 19 个训练后端（YOLO、MMDetection、timm、scikit-learn 等）与 ONNX 推理，导出 17 种格式；通过 Iroh QUIC 实现无服务器 P2P 协作与局域网浏览器分享。Windows/Linux 提供预编译包，macOS 需源码构建且未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAM 辅助分割本地 ONNX 运行，无需云与 API key
- 19 个本地训练后端 + 5 家云训练渠道（含 Colab 免费自动化）
- Iroh QUIC 的 P2P 协作：角色、任务分配、数据审批
- 23 种项目类型，17 格式导出、8 格式导入自动检测

## 适用场景

- 为计算机视觉项目离线标注检测/分割数据集
- 团队无中心服务器地分布式标注并审批数据
- 标注后在应用内直接训练并导出 ONNX/TFLite 模型
- 从 PDF/视频/音频等多源数据构建标注数据集

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open-source desktop platform for ML dataset annotation, training, and collaboration
> L162: ### Integrated ML Training (19 Backends)
> L247: Real-time collaborative annotation powered by Iroh (QUIC). No central server,

## 星数曲线

```mermaid
xychart-beta
    title "Debaq/Annotix 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-18 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `06a08394c1a0` · [字段定义](../../DATASET.md)*
