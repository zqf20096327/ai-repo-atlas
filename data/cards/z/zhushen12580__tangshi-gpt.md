# zhushen12580/tangshi-gpt

⭐ 166 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/zhushen12580/tangshi-gpt) · [官网](https://zhushen12580.github.io/tangshi-gpt/) · 个人维护 · 中文 README

**浏览器内从零训练 1M 参数 GPT 生成五言绝句的教学演示**

纯浏览器端项目：用 TensorFlow.js 手写 decoder-only GPT（3 层 4 头，约 106 万参数），在浏览器里用 WebGPU/WebGL/CPU 后端训练 3605 字符级词表，数据为 3672 首五言绝句。实时展示损失曲线、每 50 步采样诗歌、3×4 注意力热力图；支持温度调节、五绝格式掩码开关、IndexedDB 存档续训、后端自检降级。无 Python、无 GPU 驱动、无 API key。在线演示直接可用，本地运行需 Node.js 22.12+。明确说明模型会过拟合记忆训练集、学不到语义。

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

- 浏览器内训练约 1.06M 参数的字符级 GPT，实时损失曲线与验证损失
- 每 50 步采样诗歌并标注步数与验证损失，3 层 × 4 头注意力热力图可逐格读取权重
- WebGPU → WebGL → CPU 自检降级，checkpoint 存 IndexedDB 可暂停续训
- 数据集 3672 首绝句来自 chinese-poetry (MIT) 固定 commit，可一条命令逐字节重建

## 适用场景

- 直观观察字符级语言模型从随机字符到学会诗歌格式的训练过程
- 查看 Transformer 各层各头的注意力分布来理解注意力机制
- 教学中展示过拟合现象（训练损失下降、验证损失上升）

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L3: Train a ~1M-parameter GPT from random weights in your browser, and watch its poems turn from random characters into 
> L27: - **Live training**: the loss per step and a smoothed EMA, the validation loss every 50 steps, the random baseline 
> L99: - **Model** (`src/model.ts`): a decoder-only GPT with pre-LayerNorm, 3 layers, 4 heads, d_model 128, FFN 512, GELU,

## 星数曲线

```mermaid
xychart-beta
    title "zhushen12580/tangshi-gpt 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 72 --> 174
    line [80, 118, 123, 140, 159, 166]
```

2026-12-12 80 → 2026-12-17 166（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d593e1e7159d` · [字段定义](../../DATASET.md)*
