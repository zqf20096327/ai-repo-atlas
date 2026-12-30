# pgeedh/OpenVelo

⭐ 44 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/pgeedh/OpenVelo) · 个人维护

**骑行者用 30 秒手机视频本地完成自行车 Fitting 测量**

OpenVelo 是一个本地运行的自行车 fitting 分析工具：用户上传或录制 30 秒侧向踩踏视频，程序用 MediaPipe（可选 RTMPose）做姿态估计，经腿部身份追踪（Viterbi）、滤波清洗、曲柄角建模（鲁棒傅里叶回归）输出膝关节、髋、躯干等角度及 95% 置信区间，并生成排序的调整建议与 PDF 报告。全部处理在本机离线完成，无需账号、API key 或云服务。安装需 conda 或 venv 环境，通过 python app.py 启动 Web 界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从手机视频提取关节角度并给出 95% 置信区间（stroke bootstrap）
- 双状态 Viterbi 追踪修复左右腿标签互换
- 内置 saddle-height simulator 与侧对比分析视频导出
- 完全离线运行，视频与结果不出本机

## 适用场景

- 在家自查骑行姿势，调整座垫高度后再拍视频对比
- 为铁三训练记录并跟踪 fit 变化历史
- 生成带骨架叠加的分析视频发给教练参考

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: **OpenVelo** is a studio-grade bike fit from a short phone video: no fitter, no appointment, no subscription. It tr
> L99: Each frame is processed by **MediaPipe Pose Landmarker Heavy** (33 landmarks including heel and toe, bundled in `sr

## 星数曲线

```mermaid
xychart-beta
    title "pgeedh/OpenVelo 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 34 --> 45
    line [35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 44]
```

2026-12-01 35 → 2026-12-30 44（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c075ada7f0ee` · [字段定义](../../DATASET.md)*
