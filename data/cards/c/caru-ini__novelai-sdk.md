# caru-ini/novelai-sdk

⭐ 46 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/caru-ini/novelai-sdk) · [官网](https://caru-ini.github.io/novelai-sdk/) · 个人维护 · 中文 README

**给 Python 开发者的 NovelAI 图像生成 API SDK**

面向 NovelAI 图像生成 API 的非官方 Python SDK，要求 Python 3.10+，以 Pydantic v2 做参数校验并提供完整类型提示。支持 nai-diffusion-4.5/5 系列模型、SSE 流式进度、角色参考图、多角色定位、ControlNet（Vibe Transfer）、图生图、批量生成、Director Tools（线稿/上色/去背景/2x 放大）与 Anlas 成本估算，附命令行入口。文本生成标注为规划中；需要有效的 NovelAI 订阅账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pydantic v2 校验与完整类型提示，双层模型架构（用户模型/API 模型）
- 支持角色参考、多角色定位、ControlNet、Director Tools 与 SSE 流式生成
- 提供 pip/uv 安装与 CLI 命令行生成入口
- Anlas 成本估算（注明为近似值，非计费依据）

## 适用场景

- 在 Python 脚本或应用中调用 NovelAI 生成图片
- 用角色参考图保持角色外观一致性
- 多角色构图与姿态控制的批量出图
- 生成前估算 Anlas 消耗

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: A modern, type-safe Python SDK for NovelAI's image generation API. Features robust validation with Pydantic v2 and 
> L21: - Python 3.10+ with full type hints and Pydantic v2 validation

## 星数曲线

```mermaid
xychart-beta
    title "caru-ini/novelai-sdk 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-12-04"]
    y-axis "stars" 43 --> 47
    line [44, 46, 46]
```

2026-11-01 44 → 2026-12-04 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `b0877322adba` · [字段定义](../../DATASET.md)*
