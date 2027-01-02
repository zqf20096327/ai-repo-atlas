# finiking/model-lab

⭐ 18 · HTML · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/finiking/model-lab) · [官网](https://lab.finiyang.com/) · 个人维护 · 中文 README

**个人维护的 LLM 3D 生成基准作品集：同提示词对比各模型产出**

归档作者公开发布的 3D WebGL/着色器/物理/UI 基准测试的完整可验证产物：46 个主题、86 个由 GPT、Gemini、Claude、Kimi 等前沿模型在相同提示词下生成的 TypeScript/WebGL 构建版本，存放于 specimens/ 目录（去除 node_modules），并附原始提示词与每主题 README。通过 lab.finiyang.com 提供零安装的浏览器内并排分屏对比播放。本地运行仅需 git clone 后对单个 specimen 启动静态服务。非商业学习/基准复现免费，需署名；商业用途另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 主题 / 86 个模型生成的干净源码构建版本，附原始提示词
- 同提示词 A/B 并排分屏对比（lab.finiyang.com 零安装播放）
- 覆盖空间推理、WebGL 着色器、程序化几何、运动学与 WebAudio 合成
- 提供 git clone 后本地运行单个 specimen 的说明

## 适用场景

- 用同一提示词横向评估不同前沿模型的代码生成表现
- 研究各模型生成的 WebGL/着色器/程序化几何源码写法
- 复现或扩展这些基准测试场景

## 场景标签

`模型评测` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L56: Most AI coding demos stop at a compressed screen recording. **Model Lab** archives the complete, verifiable artifac
> L58: - **Same-prompt A/B head-to-head comparisons** across Claude, Gemini, GPT, Kimi, and more — testing single-pass spa
> L119: ├── specimens/              # All 46 topics (86 clean source builds + per-topic README & prompts)

## 星数曲线

```mermaid
xychart-beta
    title "finiking/model-lab 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 17, 18, 18]
```

2026-12-28 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c0cc98c89e7a` · [字段定义](../../DATASET.md)*
