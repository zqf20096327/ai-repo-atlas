# THISHA-SAMPATH/physics-informed-molecular-transport

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/THISHA-SAMPATH/physics-informed-molecular-transport) · 个人维护

**给单颗粒追踪研究者的组间比较工具：避免伪差异**

面向单颗粒追踪实验的统计比较工具：以单个细胞（而非单条轨迹）为证据单位计算均方位移并做 Welch t 检验，测量按轨迹计数造成的假阳性率（26 种条件下 43-75%），并按细胞均值方法降至 4%。输入 CSV 或 TrackMate XML，输出通俗文字结果，内置数据完整性检查（重复影片、单位不一致、样本过少时警告）。不含轨迹追踪与运动类型识别功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以细胞为单位的组间比较方法，假阳性率 4%
- 读取 CSV（track_id, frame, x, y）与 TrackMate XML
- 内置数据问题检查：重复/片段影片、单位不一致、样本量不足时警告或停止
- 输出通俗文字形式的结果区间与 p 值

## 适用场景

- 比较药物处理前后细胞内分子运动是否有差异
- 比较突变体与对照细胞的蛋白扩散行为
- 评估单颗粒追踪数据的样本量是否足以支持结论

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L41: ## The tool
> L73: Track value: logarithm of the mean squared step between neighbouring frames. Movie value: mean over its tracks. The

## 星数曲线

```mermaid
xychart-beta
    title "THISHA-SAMPATH/physics-informed-molecular-transport 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `52a9914a8198` · [字段定义](../../DATASET.md)*
