# rbischof/windinet

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/rbischof/windinet) · [官网](https://rbischof.github.io/windinet_web/) · 个人维护

**科研工具：用视频扩散模型快速预测城市风场**

WinDiNet 将 LTX-Video 视频扩散 transformer 微调为城市风场 CFD 仿射的可微代理模型：输入建筑底面图与入口风速/场地尺寸标量，生成 112 帧速度场 rollout，输出 NPZ 速度场与 MP4 可视化。在 10,000 次 CFD 模拟上微调，推理在 1 秒内完成。支持物理约束损失（不可压缩、壁面无穿透）的 VAE 解码器微调、两阶段训练流程、指标评估（vRMSE/MAE/谱散度等），以及基于可微代理的建筑布局逆向优化。面向 CFD 与城市风环境研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用 LTX-Video 扩散 transformer 作为可微 CFD 代理，112 帧速度场推理低于 1 秒
- 物理约束损失（不可压缩性、壁面无穿透）微调 VAE 解码器
- 提供 3 个模型变体（windinet/dpa-ltxv/dpa-wan2.2），checkpoint 首次运行自动下载
- 逆向设计模块支持自定义目标函数与可微建筑形状参数化

## 适用场景

- 由建筑底面图快速预测城市风场速度分布
- 优化建筑布局以提升行人风舒适度
- 用自定义损失扩展逆向优化目标
- 评估代理模型与 CFD 真值的误差指标

## 场景标签

`科研工具` `微调` · 领域:学习与行业

## 证据(README 行号)

> L13: WinDiNet repurposes the LTX-Video video diffusion transformer as a fast, differentiable surrogate for computational
> L78: Each prediction is saved as `{name}.npz` and `{name}.mp4`:

## 星数曲线

```mermaid
xychart-beta
    title "rbischof/windinet 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-19", "2026-12-22"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-23 17 → 2026-12-22 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c0757c83eb10` · [字段定义](../../DATASET.md)*
