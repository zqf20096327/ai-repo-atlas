# kaushikharsh99/skemora

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kaushikharsh99/skemora) · [官网](https://skemora.vercel.app) · 个人维护

**面向开发者/研究者的神经网络架构交互可视化与逐层前向讲解工具**

读取 Hugging Face 模型配置与 SafeTensors 头部，生成 2D 架构图、WebGL2 3D 张量图谱与逐步前向传播讲解，全部在浏览器端执行，不下载权重、无需 Python 服务。支持从公开 HF repo ID 加载或本地拖入 .safetensors 做仅头部检查（文件不经上传）。通过 HTTP Range 请求读取张量元数据并给出核验徽章（形状一致性、部分分片、配置估算）。覆盖 18 个域族与 268 个子族；3D 视图需浏览器支持 WebGL2；讲解动画使用模拟激活而非执行模型权重。本地运行需 Node.js 20+，另有可选 FastAPI 后端与 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 HF 配置与 SafeTensors 头部并做形状一致性核验徽章
- WebGL2 3D 张量图谱与 2D 架构图，可导出 SVG/PNG
- 本地 .safetensors 仅头部检查，权重不出本机
- 逐步前向传播讲解（模拟激活，非执行权重）

## 适用场景

- 贴入 HF 模型 ID 查看架构图与张量形状
- 私有模型只检查分片头部不做权重下载
- 对比两个兼容模型的架构差异
- 为幻灯片导出架构图 SVG/PNG

## 场景标签

 · 领域:AI 模型可视化/理解工具

## 证据(README 行号)

> L17: Skemora turns Hugging Face model configurations and SafeTensors headers into interactive 2D architecture diagrams, 
> L19: Everything runs directly in your browser. Start from a public Hugging Face repo ID or drop in local `.safetensors` 
> L69: Start with **Overview** for macro topology, switch to **Modules** to inspect a single block, or use **Deep** to che

## 星数曲线

```mermaid
xychart-beta
    title "kaushikharsh99/skemora 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 24 --> 28
    line [25, 27, 27]
```

2026-12-20 25 → 2026-12-25 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7625fd7dad91` · [字段定义](../../DATASET.md)*
