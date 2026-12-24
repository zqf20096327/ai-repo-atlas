# oxynet-cpet/pyoxynet

⭐ 27 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/oxynet-cpet/pyoxynet) · [官网](https://oxynet-cpet.github.io/pyoxynet/) · 组织维护

**对 CPET 数据输出运动强度域与通气阈值的本地研究模型库**

pyoxynet 是基于 Oxynet 论文方法的开源研究包：输入逐秒的 CPET 信号（VO2、VCO2、VE、PetO2、PetCO2、HR），输出 moderate/heavy/severe 三个运动强度域的逐秒概率及 VT1、VT2 交叉点的时间与生理值。内置两个冻结的 LiteRT 模型（CNN 与 LSTM）与一个条件 GAN 用于生成合成 ramp 测试，附带 138 个示例测试，本地运行、不需要 TensorFlow。同组织的 Oxynet 平台是独立的托管 API 服务，模型另行训练。研究软件，非医疗器械，不输出置信度分数。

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

- 本地推理的冻结 LiteRT 模型：CNN（默认）与 LSTM 可选
- 条件 GAN 生成合成 ramp 测试，可指定 4 档体能水平
- 任意采样率可用，自动归一为 1 秒 bin 并 min-max 缩放
- 无法给出一致阈值时抛出带原因的 ValueError

## 适用场景

- 分析自己的 CPET 测试文件，得到 VT1/VT2 与强度域输出
- 生成合成 CPET 数据用于研究或测试
- 重跑 Oxynet 论文的开放版 CNN 模型方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: Give pyoxynet a test and it returns, second by second, the model's output for the moderate, heavy
> L20: outputs cross. It can also generate synthetic tests. Everything runs on your machine: the models
> L131: pyoxynet includes a conditional generative adversarial network (GAN) that generates synthetic

## 星数曲线

```mermaid
xychart-beta
    title "oxynet-cpet/pyoxynet 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-25 27 → 2026-12-24 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dfb6259b9286` · [字段定义](../../DATASET.md)*
