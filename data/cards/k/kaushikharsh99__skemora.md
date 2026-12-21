# kaushikharsh99/skemora

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/kaushikharsh99/skemora) · [官网](https://skemora.vercel.app) · 个人维护

**在浏览器中可视化与讲解 AI 模型架构的工具**

Skemora 从 Hugging Face 模型配置与 SafeTensors 元数据生成交互式架构图，提供 2D 架构图、WebGL2 3D 张量图，并逐步演示前向传播（模拟，非读取运行时激活）。可在线打开公开模型或本地导入 .safetensors 检查点（仅内存、不落盘），通过验证徽章区分实测与估算信息。前端为 Node.js/Vite 静态站点，另有可选 FastAPI 后端提供架构数据与导出 API，支持 Docker Compose 双服务运行。目录覆盖 18 个模型家族、268 个子族。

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

- 从 HF 配置与 SafeTensors 头生成 2D 架构图与 WebGL2 3D 张量图
- 本地 .safetensors 导入仅在浏览器内存读取，无需 Python 服务
- 验证徽章区分检查点实测数据与配置估算，含形状不匹配警告
- 可选 FastAPI API 提供架构数据、张量清单与图表导出

## 适用场景

- 粘贴 Hugging Face 模型 ID 查看其注意力头维度与残差连接
- 导入本地分片检查点核对张量形状与参数量
- 导出 SVG/PNG 架构图用于文档或幻灯片

## 场景标签

 · 领域:AI 模型可视化/教育工具

## 证据(README 行号)

> L13: Skemora builds interactive diagrams from Hugging Face model configurations and SafeTensors metadata. Use it to trac
> L71:  Optional FastAPI server
> L73: Use the Python API for programmatic access to architecture data, tensor inventories, graphs, and diagram exports. F

## 星数曲线

```mermaid
xychart-beta
    title "kaushikharsh99/skemora 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 24 --> 28
    line [25, 27]
```

2026-12-20 25 → 2026-12-21 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `673b50e22cac` · [字段定义](../../DATASET.md)*
