# abundance-company/orion

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/abundance-company/orion) · [官网](https://orion.abundance.company) · 组织维护

**从头戴立体相机视频做 3D 双手追踪的模型库**

Orion 从头戴式立体相机的左右视频中追踪佩戴者双手，输入校正后的立体视频与相机标定，输出每帧每手 21 个关节的米制 3D 坐标。仓库提供 orion-s 与 orion-tiny 两个变体，流水线分三步：RTMDet 手部检测、StereoFTL3D 关节模型、CPU 端三角化与跨帧跟踪平滑。权重首次运行时从 Hugging Face 下载。限制：只追踪佩戴者本人，超过 5 帧的空隙不填补。代码采用 Apache License 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入校正立体视频与标定，输出米制 21 关节 3D 坐标
- orion-s/orion-tiny 两个变体，仅检测器不同（RTMDet-s/tiny）
- 提供 CLI（orion-track）与 Python API 两种用法
- 附 4 秒示例片段，A100 上实测 89.4/91.6 立体帧每秒

## 适用场景

- 对头戴相机采集的自我中心视频做双手 3D 追踪
- 为机器人操作研究获取手部关节轨迹数据
- 处理手工艺等工位场景下的同步立体双目视频

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L8: Orion tracks both of the wearer's hands in 3D from a head-worn stereo camera. You give it the left and right video a
> L24: 2. **Joint model.** Reads the left and right crop of a hand together, lines the two views up in 3D using the camera
> L35: Python 3.10 or newer and PyTorch 2.1 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "abundance-company/orion 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 32
    line [18, 21, 23, 24, 25, 26, 28, 29, 30, 31, 31]
```

2026-12-12 18 → 2027-01-02 31（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a7c95f617ad3` · [字段定义](../../DATASET.md)*
