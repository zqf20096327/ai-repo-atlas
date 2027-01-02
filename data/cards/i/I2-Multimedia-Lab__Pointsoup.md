# I2-Multimedia-Lab/Pointsoup

⭐ 22 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/I2-Multimedia-Lab/Pointsoup) · [官网](https://doi.org/10.24963/ijcai.2024/595) · 组织维护

**面向科研的点云几何神经编解码器（IJCAI 2024），支持压缩与解压**

IJCAI 2024 论文的官方实现，提供基于深度学习的点云几何压缩/解压流程：注意力编码器提取局部窗口特征，解码端通过折叠式生成器快速重建点坐标，README 报告解码速度较 G-PCCv23 Trisoup 提升约 90~160 倍。提供 conda/sh 环境创建脚本、示例点云与训练好的模型（761k 参数，约 2.9MB），依赖外部 tmc3 工具做 predtree 编码、PccAppMetrics 计算 D1 PSNR。README 注明在高码率下率失真性能低于 G-PCC Octree，且不适用于分布不均匀的 LiDAR 帧点云。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 compress.py / decompress.py 压缩与解压脚本及训练好的模型
- 单模型（2.9MB）支持变码率控制，通过 local_window_size 调节压缩率
- 附带示例点云数据与 PccAppMetrics 评测流程
- 提供 yml 与 sh 两种环境复现方式

## 适用场景

- 复现论文中的点云压缩与 PSNR 评测实验
- 对大规模场景点云做低解码延迟压缩
- 在压缩流程中调整 local_window_size 控制压缩比

## 场景标签

 · 领域:3D 视觉/点云压缩

## 证据(README 行号)

> L9: > Despite considerable progress being achieved in point cloud geometry compression, there still remains a challenge 
> L50: python ./compress.py \

## 星数曲线

```mermaid
xychart-beta
    title "I2-Multimedia-Lab/Pointsoup 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-31 22 → 2027-01-02 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `281d489b4c03` · [字段定义](../../DATASET.md)*
