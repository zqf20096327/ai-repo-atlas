# lucidrains/transfusion-pytorch

⭐ 1,414 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lucidrains/transfusion-pytorch) · 个人维护

**面向研究者的 Transfusion 多模态模型 PyTorch 实现**

MetaAI 论文 Transfusion（单一多模态模型同时预测文本 token 与扩散图像）的 PyTorch 实现。本仓库用 flow matching 替代扩散（受 Flux 启发），并尝试扩展到任意数量模态：支持注册因果离散与连续流模态、配置各模态编解码器、批内并行交错采样（sample_many 共享 kv-cache 与 odeint 轨迹）、生成时强制起始模态、预填充演示视频到 KV cache 后采样动作块。安装方式为 pip，另附多个可运行训练示例脚本。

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

- flow matching 替代扩散的多模态（文本+图像等）统一模型实现
- 支持注册任意数量的离散/连续模态及各模态编解码器
- sample_many 批内并行采样：文本共享 kv-cache 前向、模态共享 odeint 轨迹
- 生成起始模态强制与 prefill 演示视频到 KV cache 的动作块采样

## 适用场景

- 复现或研究 Transfusion 式文本+图像联合训练
- 训练自定义组合（文本/音频/图像/视频）的多模态模型
- 基于演示视频条件生成机器人动作块

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: Pytorch implementation of Transfusion, "Predict the Next Token and Diffuse Images with One Multi-Modal Model", from 
> L7: In this repo, we will substitute diffusion with flow matching given the success of Flux from Black Forest Labs (but 

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/transfusion-pytorch 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-12", "2026-12-25"]
    y-axis "stars" 1411 --> 1415
    line [1412, 1413, 1414, 1414]
```

2026-11-26 1,412 → 2026-12-25 1,414（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `34f5339a1563` · [字段定义](../../DATASET.md)*
