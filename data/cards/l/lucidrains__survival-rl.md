# lucidrains/survival-rl

⭐ 14 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/survival-rl) · 个人维护

**面向强化学习研究者的生存分析 RL 算法 PyTorch 实现**

对 Inria Tiofack 等人提出的 Survival RL 方法的 PyTorch 探索实现：HazardCritic 以最大似然训练预测事件首次到达的时间 bin，右删失样本按 cutoff 处理；训练后可通过 PolicyExtractor 从单个或多个 critic 提取到达/避开事件的策略，negate 选项反转目标方向。另提供 DwellCurriculum 课程机制、HazardCriticCompetitive 变体，以及基于 MuJoCo WASM 前端的 MicroDuck 步态与双目视觉公寓导航训练演示。面向 RL 研究者使用，需 PyTorch 环境。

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

- HazardCritic 对状态/动作/事件批量预测事件首次到达时间 bin，最大似然训练并支持右删失
- PolicyExtractor 支持多 critic 组合提取策略，negate 选项可到达或避开事件
- HazardCriticCompetitive 变体：时间 bin 通过 softmax 竞争单一质量
- MicroDuck 演示含 MuJoCo WASM 交互前端，可从零训练并加载策略

## 适用场景

- 将生存分析引入目标条件强化学习研究实验
- 训练到达指定目标或规避碰撞/摔倒的策略
- 在浏览器 MuJoCo 前端中交互测试训练好的导航策略

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L15: `HazardCritic` takes a batch of states, actions and events, and predicts the time bin in which the event is first r
> L24: Once trained, a policy can be extracted for reaching the event, or avoiding it with `negate = True`, given any acto

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/survival-rl 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f9d8f3a90bda` · [字段定义](../../DATASET.md)*
