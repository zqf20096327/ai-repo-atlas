# h3nock/scriptify

⭐ 13 · Python · 推送 2026-12-24 · [GitHub](https://github.com/h3nock/scriptify) · [官网](https://scriptify.h3nok.dev/) · 个人维护

**给开发者的手写笔迹生成模型：文本转笔尖轨迹序列**

基于 Alex Graves 的 LSTM+注意力论文、在 IAM On-Line 手写数据库上训练的 PyTorch 模型，将文本生成为笔尖坐标序列。仓库分三部分：ml 训练管线（Conda 环境、支持多机多卡 DDP 训练、日志到 Weights & Biases）、FastAPI 推理服务（返回 [x,y,pen_up] 点列）、React+TypeScript 前端演示。仓库不含训练好的权重，需自行申请 IAM 数据集并训练；前端默认连接托管 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 层 LSTM + 字符软注意力，每步输出 20 个高斯混合的笔尖偏移
- 采样偏置参数控制书写工整程度（0.8–5）
- 支持多 GPU/多机 DDP 分布式训练脚本
- FastAPI 推理 API 提供 /docs 文档与 curl 示例

## 适用场景

- 把文本渲染成手写笔迹动画用于演示页面
- 在自建集群上分布式训练序列生成模型
- 通过 API 把手写生成集成到自己的应用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Scriptify generates handwriting from text as a sequence of pen strokes. The model is an LSTM with attention, trained
> L33: - 3-layer LSTM with soft attention over the characters

## 星数曲线

```mermaid
xychart-beta
    title "h3nock/scriptify 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `13770d291161` · [字段定义](../../DATASET.md)*
