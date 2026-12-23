# 0xPayne/mlp3ds

⭐ 10 · C · MIT · 推送 2026-12-17 · [GitHub](https://github.com/0xPayne/mlp3ds) · [官网](https://0xpayne.github.io/mlp3ds/) · 个人维护

**给 3DS 自制软件开发者的 C99 多层感知机库**

mlp3ds 是面向 Nintendo 3DS homebrew 的 C99 神经网络库，构建多层感知机：程序内运行推理、在主机上从玩家输入实时训练（低优先级线程，最慢帧保持 16.7ms），或加载 PC 端 PyTorch/Keras 导出的权重。仅依赖 libc 与 libm，六个文件不足千行。提供手势识别、触屏手写数字、弹球预测三个示例应用，从 releases 下载 .3dsx 放入 SD 卡即可运行；编译 3DS 应用需 devkitPro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 3DS 主机上边运行边训练，训练线程不阻塞游戏帧
- tools/export_mlp3.py 可导入 PyTorch 或 Keras 模型权重
- -DMLP3DS_NO_TRAINING 去除训练代码以降低内存占用
- 附 Old 3DS 上的速度与内存基准表（三种网络规模）

## 适用场景

- 在 3DS 游戏里从玩家示教学手势并实时识别
- 触屏手写数字的板端训练与识别
- 把 PC 上训练好的权重打进 .3dsx 直接推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Neural networks for Nintendo 3DS homebrew. mlp3ds is a C99 library that builds multilayer perceptrons. It runs a net
> L7: A network takes a fixed number of floats, such as 60 gyroscope readings or the 784 pixels of a drawing. It gives bac
> L21: - **Learn from the player.** The console trains while your program runs, on a thread below the main loop's priority

## 星数曲线

```mermaid
xychart-beta
    title "0xPayne/mlp3ds 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7 --> 12
    line [8, 10, 11, 10, 10]
```

2026-12-19 8 → 2026-12-23 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7ef1b01dfca5` · [字段定义](../../DATASET.md)*
