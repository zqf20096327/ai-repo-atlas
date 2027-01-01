# kaushikharsh99/skemora

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/kaushikharsh99/skemora) · [官网](https://skemora.vercel.app) · 个人维护

**浏览器中可视化 AI 模型架构与前向传播的交互工具**

读取 Hugging Face 模型配置与 SafeTensors 头，生成 2D 架构图、WebGL2 3D 张量图谱和逐步前向传播讲解；支持粘贴公开 HF 模型 ID 或在浏览器内本地读取 .safetensors 头（仅头信息，不上传权重）。覆盖 18 个域家族、268 个子家族，带形状一致性校验徽章。100% 客户端运行，无需下载权重或 Python 服务端；3D 视图需 WebGL2，walkthrough 使用模拟激活而非执行模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 HF 模型 ID 生成 2D 架构图，可导出 SVG/PNG
- WebGL2/Three.js 3D 张量图谱，展示真实张量形状与体量
- 通过 HTTP Range 请求只读取 SafeTensors 头，不下载完整权重
- 本地 .safetensors 头检查，数据不离开浏览器

## 适用场景

- 为文档和幻灯片导出模型架构图
- 检查 Hugging Face 模型的张量形状与投影维度
- 本地私下检查 safetensors 检查点头信息
- 逐步讲解前向传播过程用于学习模型结构

## 场景标签

 · 领域:AI 模型可视化/教育

## 证据(README 行号)

> L17: Skemora turns Hugging Face model configurations and SafeTensors headers into interactive 2D architecture diagrams, 
> L78: Start with **Overview** for macro topology, switch to **Modules** to inspect a single block, or use **Deep** to che

## 星数曲线

```mermaid
xychart-beta
    title "kaushikharsh99/skemora 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 31
    line [25, 27, 28, 29, 30, 30]
```

2026-12-20 25 → 2027-01-01 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `cb68bded7d0b` · [字段定义](../../DATASET.md)*
