# kaushikharsh99/skemora

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kaushikharsh99/skemora) · [官网](https://skemora.vercel.app) · 个人维护

**在浏览器中交互式查看 AI 模型架构与逐层前向传播的工具**

Skemora 将 Hugging Face 模型配置与 SafeTensors 头解析为交互式 2D 架构图、WebGL2 3D 张量图谱和逐步前向传播讲解，覆盖 18 个领域族、268 个子族。全部计算在浏览器端完成，支持粘贴公开 HF 模型 ID 或在本地拖入 .safetensors 文件做仅头部的隐私检查（权重不离开本机）。通过 HTTP Range 请求读取远程模型张量头并给出一致性校验徽章。本地运行需 Node.js 20+ 与 npm，另提供可选 Python 3.11+ FastAPI 后端与 Docker Compose 部署。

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

- 读取 Hugging Face 配置与 SafeTensors 头生成 2D 架构图与 3D 张量图谱
- 逐步前向传播讲解，使用模拟激活而非执行模型权重
- 本地 .safetensors 文件浏览器内切片读取头部，零上传
- SafeTensors Verified / Mismatch Warning 等校验徽章

## 适用场景

- 研究 Hugging Face 模型的层结构与张量维度
- 生成用于幻灯片和文档的架构示意图（SVG/PNG）
- 本地私有检查点的仅头部快速检查
- 并排比较两个兼容模型的结构

## 场景标签

 · 领域:AI 开发工具/模型可视化

## 证据(README 行号)

> L17: Skemora turns Hugging Face model configurations and SafeTensors headers into interactive 2D architecture diagrams, 
> L19: Everything runs directly in your browser. Start from a public Hugging Face repo ID or drop in local `.safetensors` 
> L78: Start with **Overview** for macro topology, switch to **Modules** to inspect a single block, or use **Deep** to che

## 星数曲线

```mermaid
xychart-beta
    title "kaushikharsh99/skemora 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 24 --> 30
    line [25, 27, 28, 29]
```

2026-12-20 25 → 2026-12-28 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e0d304e87852` · [字段定义](../../DATASET.md)*
