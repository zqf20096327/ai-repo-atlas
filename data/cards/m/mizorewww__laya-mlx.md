# mizorewww/laya-mlx

⭐ 7,172 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mizorewww/laya-mlx) · [官网](https://pypi.org/project/laya-mlx/) · 个人维护 · 中文 README

**MLX 原生运行时：在 Apple Silicon 上做毫秒级类型化决策**

将 Laya 权重移植到 MLX 的推理包：通过单次双向前向传播，对受限问题（选项选择、量表打分、真假判断）输出校准概率，不生成 token、不依赖 PyTorch 或云 API。要求 Apple Silicon、macOS 14+、Python 3.11+。提供语言路由、批处理、置信度门槛、大选项集短路、CLI/HTTP/MCP 服务及 LangChain 等集成 extras。为上游 v0.7.1 的独立移植，训练与微调不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向传播输出校准概率，不生成 token
- M3 Max 上短问题中位延迟 13.4 ms（多语言 7.4 ms）
- 提供 CLI、HTTP、MCP 服务与 LangChain/LlamaIndex 等集成
- 三个预转换 MLX 检查点（421M/322M）附模型卡与校验和

## 适用场景

- 在 Apple Silicon 本地对约束问题输出概率决策
- 为游戏循环等低延迟场景做每帧选项判断
- 通过 CLI/HTTP/MCP 把决策服务接入现有流程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Laya answers constrained questions (pick an option, score against a rubric, judge true or
> L10: Laya weights in MLX,

## 星数曲线

```mermaid
xychart-beta
    title "mizorewww/laya-mlx 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7137 --> 7173
    line [7140, 7143, 7142, 7145, 7146, 7151, 7153, 7155, 7153, 7151, 7154, 7155, 7157, 7160, 7162, 7163, 7160, 7162, 7164, 7166, 7167, 7170, 7170]
```

2026-12-03 7,140 → 2027-01-02 7,170（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d54147da750c` · [字段定义](../../DATASET.md)*
