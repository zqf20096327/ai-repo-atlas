# johnmarktaylor91/torchlens

⭐ 724 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/johnmarktaylor91/torchlens) · 个人维护

**给研究者/开发者检查与干预任意神经网络每步运算的工具库**

Python 库，核心函数 tl.trace 可对任意 PyTorch 模型记录前向传播中每个操作的激活与梯度、完整计算图及 800+ 元数据字段，无需修改模型代码、添加 hook 或 wrapper。在此之上提供选择器、多种捕获速度选项、可视化、基于 do-calculus 的干预编辑、多 trace 比对与调试工具（NaN 定位、死单元、梯度健康检查）。支持含循环与条件分支的动态模型，并在 PyPI 发布，附教程与模型集。README 说明了首次 trace 的开销约为普通前向的数倍到数十倍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次 tl.trace 记录全部操作级激活、梯度与 800+ 元数据字段
- 选择器按函数、模块、下游因果影响等条件选取激活
- do-calculus 语法的干预：消融、激活修补等 20+ 内置编辑
- 支持 rolled/unrolled 计算图可视化与 Bundle 多 trace 比对

## 适用场景

- 提取任意模型每层中间激活用于机制可解释性研究
- 做消融与激活修补实验并比较干预前后的差异
- 调试模型：定位产生 NaN 的操作、找死单元与梯度爆炸
- 绘制模型计算图并按执行时间/内存等元数据着色

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **Inspect, visualize and intervene on any operation in any neural network.**
> L28: Other aspects are just plumbing, and while tedious, they are finite: the same small set of tasks for every model, l
> L30: The modest goal of TorchLens is to fix these plumbing problems once and for all, so you and your agents can spend y

## 星数曲线

```mermaid
xychart-beta
    title "johnmarktaylor91/torchlens 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 713 --> 725
    line [714, 715, 716, 718, 719, 720, 721, 722, 724, 724]
```

2026-12-03 714 → 2027-01-02 724（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `39422e94acd7` · [字段定义](../../DATASET.md)*
