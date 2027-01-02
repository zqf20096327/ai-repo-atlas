# zhushen12580/tangshi-gpt

⭐ 204 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/zhushen12580/tangshi-gpt) · [官网](https://zhushen12580.github.io/tangshi-gpt/) · 个人维护 · 中文 README

**浏览器内从零训练百万参数 GPT 写唐诗的可视化教学应用**

纯浏览器端应用，用 TensorFlow.js（WebGPU/WebGL/CPU 后端自动回退）从随机权重训练约 100 万参数的字符级 GPT，观察其生成唐诗五言绝句的变化。提供实时损失曲线与基线对照（unigram/bigram）、每 50 步采样诗句、3 层×4 头注意力热力图、下一字概率面板、主题与藏头约束采样、IndexedDB 检查点存取。数据集随仓库附带，安装后无需联网；小数据集约 3 分钟即过拟合，README 明确说明模型学到的是词汇与格式而非语义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGPU/WebGL/CPU 三后端自动回退，各需通过前向/反向自检
- 损失曲线带 ln(V)/unigram/bigram 三条基线，量化学到多少
- 注意力热力图 3 层×4 头可交互查看具体权重数值
- 模型用 TensorFlow.js 核心算子手写，210 行带中文注释

## 适用场景

- 直观理解 GPT 训练过程中损失曲线与过拟合现象
- 通过注意力热力图观察 transformer 各头关注的字
- 教学演示：浏览器里几分钟完成一次小模型训练

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Train a ~1M-parameter GPT from random weights in your browser, and watch its poems turn from random characters into 
> L40: - **Automatic fallback**: WebGPU, then WebGL, then CPU. Each backend must pass a quick forward/backward self-test b

## 星数曲线

```mermaid
xychart-beta
    title "zhushen12580/tangshi-gpt 星数(近 19 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 68 --> 214
    line [80, 118, 123, 140, 159, 166, 176, 179, 181, 184, 187, 191, 192, 193, 196, 197, 200, 202, 202]
```

2026-12-12 80 → 2027-01-02 202（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7a1e9c7fd76e` · [字段定义](../../DATASET.md)*
